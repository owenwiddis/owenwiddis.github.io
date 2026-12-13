---
title: "Alabama Tornado Analysis"
categoryLabel: "GIS · Data analysis"
category: gis
section: si
summary: "How have tornado frequency, intensity, and inflation-adjusted damages changed in Alabama from 1950 to 2025?"
date_label: "Fall 2025"
tools: ["R", "ArcGIS Online", "Linear regression", "Mann-Kendall test"]
role: "Independent research project"
thumb: /assets/thumbs/alabama-tornado-analysis.svg
cover: /assets/covers/alabama-tornado-analysis.png
github: https://github.com/owenwiddis/Alabama-Tornado-Analysis
featured: true
year: 2025
sort_key: 202499
order: 1
---

## Background

In 2008, while on a family trip to the Wisconsin Dells, we were forced to take shelter in a roadside ditch to escape an oncoming tornado. Thankfully, we emerged unharmed, but the experience left a lasting impression on me. As I grew older, that encounter sparked an interest in tornadoes and their effects on infrastructure, the environment, and the lives of those in their path.

## Research Question

With growing concern about climate change and its potential impact on storm intensity, I became interested in exploring how shifts in atmospheric conditions have influenced tornadoes. Specifically, I wanted to investigate whether or not there is an effect on inflation-adjusted damage costs from tornadoes in Alabama from 1950–2025.

### Intensity variables

To measure the intensity of a given storm, I considered several variables. In 1971, Ted Fujita developed the Fujita Scale to distinguish between weak and strong tornadoes. This scale was quickly adopted by the meteorological community; however, long-term use revealed several inconsistencies and inaccuracies in storm ratings. Researchers at Texas Tech University proposed the Enhanced Fujita (EF) Scale in 2004, building upon the original framework, which rates storms on a scale of 0–5, with 5 being the most intensive. The EF Scale uses damage indicators and degrees of damage to estimate wind speeds, which are then used to assign a storm's rating. The National Weather Service officially adopted the EF Scale in 2007.

It is important to note that the dataset used for this project (the Storm Events Database from the National Oceanic and Atmospheric Administration) includes both F and EF Scale ratings (F Scale: 1950–February 1, 2007; EF Scale: February 1, 2007–2025). Tornadoes that occurred prior to the development of the Fujita Scale in 1971 were rated retroactively using newspaper reports, eyewitness accounts, and other available documentation describing storm impacts.

Second, I examined damage estimates from each storm across two variables: property damage and crop damage. To account for inflation, I used the `quantmod` library to access Federal Reserve Consumer Price Index (CPI) data for each month from 1950 to 2025 and adjusted all damage estimates accordingly.

### Focus area

I selected Alabama as my focus region for several key reasons. First and foremost, Alabama experiences a high frequency of tornadic activity. Second, the state has been affected by numerous high-impact and costly tornado events, largely due to its relatively dense human and built infrastructure compared to other tornado-prone regions such as Kansas and Oklahoma, which are more predominantly rural and agricultural. As a result, Alabama represents a compelling case study, as it encompasses a mix of agricultural land use and concentrated population centers, allowing for an examination of tornado impacts across varied infrastructure types.

## Methods

### Loading the data

The data wrangling component of this project was quite tricky. While I initially attempted to clean the data in R, I transitioned to Python using the `pandas` library, which proved more efficient and painless for handling the data. The Python script accesses multiple CSV exports from the NOAA Storm Events Database and then merges them into a single dataset for analysis.

```r
# Load CSV
tornado_df <- read_csv("C:/Users/walke/Documents/umich/courses/SI544/final_proj/tornado_analysis/merged/mega_tornado_filtered.csv")
```

```text
Rows: 3377 Columns: 16
── Column specification ──────────────────────────────────
Delimiter: ","
chr  (5): BEGIN_DATE, END_DATE, CZ_NAME_STR, EVENT_TYPE, TOR_F_SCALE
dbl (11): EVENT_ID, TOR_LENGTH, TOR_WIDTH, DEATHS_DIRECT, INJURIES_DIRECT, D...

ℹ Use `spec()` to retrieve the full column specification for this data.
ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
```

```r
# Convert numeric columns
numeric_cols <- c(
  "TOR_LENGTH", "TOR_WIDTH",
  "DEATHS_DIRECT", "INJURIES_DIRECT",
  "DAMAGE_PROPERTY_NUM", "DAMAGE_CROPS_NUM"
)

tornado_df <- tornado_df %>%
  mutate(across(all_of(numeric_cols), ~as.numeric(.)))

tornado_df <- tornado_df %>%
  mutate(
    BEGIN_DATE = mdy(BEGIN_DATE),
    END_DATE   = mdy(END_DATE),
    DATE       = as.Date(BEGIN_DATE),
    YEAR       = year(BEGIN_DATE)
  )

tornado_df <- tornado_df %>%
  select(
    -EVENT_ID,
    -CZ_NAME_STR,
    -EVENT_TYPE
  )
```

### Joining CPI data and cleaning the dataframe

```r
# Download CPI from FRED (monthly)
getSymbols("CPIAUCSL", src = "FRED")
```

```text
[1] "CPIAUCSL"
```

```r
cpi_df <- CPIAUCSL %>%
  data.frame(date = index(.)) %>%
  as_tibble() %>%
  rename(CPIAUCSL = CPIAUCSL)

target_cpi <- 324.368

cpi_df <- cpi_df %>%
  mutate(adj_factor = target_cpi / CPIAUCSL)

tornado_df <- tornado_df %>%
  mutate(
    DATE = as.Date(BEGIN_DATE),
    DATE_MONTH = floor_date(DATE, unit = "month")
  )

tornado_df <- tornado_df %>%
  left_join(cpi_df, by = c("DATE_MONTH" = "date"))

tornado_df <- tornado_df %>%
  mutate(
    DAMAGE_PROPERTY_2025 = DAMAGE_PROPERTY_NUM * adj_factor,
    DAMAGE_CROPS_2025    = DAMAGE_CROPS_NUM * adj_factor,
    DAMAGE_PROPERTY_2025_DOL = dollar(DAMAGE_PROPERTY_2025),
    DAMAGE_CROPS_2025_DOL    = dollar(DAMAGE_CROPS_2025)
  )

tornado_clean <- tornado_df %>%
  select(
    DATE, YEAR,
    BEGIN_DATE, END_DATE,
    BEGIN_LAT, BEGIN_LON,
    END_LAT, END_LON, TOR_F_SCALE,
    TOR_LENGTH, TOR_WIDTH,
    DEATHS_DIRECT, INJURIES_DIRECT,
    DAMAGE_PROPERTY_NUM, DAMAGE_CROPS_NUM,
    DAMAGE_PROPERTY_2025, DAMAGE_CROPS_2025
  ) %>%
  rename(
    START_DATE = BEGIN_DATE,
    END_DATE   = END_DATE,
    START_LAT  = BEGIN_LAT,
    START_LON  = BEGIN_LON,
    END_LAT    = END_LAT,
    END_LON    = END_LON,
    TORNADO_LENGTH = TOR_LENGTH,
    TORNADO_WIDTH  = TOR_WIDTH,
    DEATHS  = DEATHS_DIRECT,
    INJURIES = INJURIES_DIRECT,
    DAMAGE_PROPERTY = DAMAGE_PROPERTY_NUM,
    DAMAGE_CROPS    = DAMAGE_CROPS_NUM,
    DAMAGE_PROPERTY_2025_USD = DAMAGE_PROPERTY_2025,
    DAMAGE_CROPS_2025_USD    = DAMAGE_CROPS_2025
  ) %>%
  mutate(
    DAMAGE_PROPERTY_2025_DOL = dollar(DAMAGE_PROPERTY_2025_USD),
    DAMAGE_CROPS_2025_DOL    = dollar(DAMAGE_CROPS_2025_USD)
  ) %>%
  arrange(DATE)

tornado_clean <- tornado_clean %>%
  mutate(
    TOR_F_SCALE_NUM = as.numeric(str_extract(TOR_F_SCALE, "\\d+"))
  )

tail(tornado_clean, 1000)
```

```text
# A tibble: 1,000 × 20
   DATE        YEAR START_DATE END_DATE   START_LAT START_LON END_LAT END_LON
   <date>     <dbl> <date>     <date>         <dbl>     <dbl>   <dbl>   <dbl>
 1 2013-02-10  2013 2013-02-10 2013-02-10      31.5     -88.2    31.6   -88.1
 2 2013-02-10  2013 2013-02-10 2013-02-10      31.6     -88.1    31.6   -87.9
 3 2013-02-10  2013 2013-02-10 2013-02-10      31.6     -87.9    31.6   -87.8
 4 2013-03-18  2013 2013-03-18 2013-03-18      34.7     -87.5    34.7   -87.5
 5 2013-03-18  2013 2013-03-18 2013-03-18      34.2     -86.2    34.2   -86.1
# ℹ 990 more rows
# ℹ 12 more variables: TOR_F_SCALE <chr>, TORNADO_LENGTH <dbl>,
#   TORNADO_WIDTH <dbl>, DEATHS <dbl>, INJURIES <dbl>, DAMAGE_PROPERTY <dbl>,
#   DAMAGE_CROPS <dbl>, DAMAGE_PROPERTY_2025_USD <dbl>,
#   DAMAGE_CROPS_2025_USD <dbl>, DAMAGE_PROPERTY_2025_DOL <chr>,
#   DAMAGE_CROPS_2025_DOL <chr>, TOR_F_SCALE_NUM <dbl>
```

### Exploratory data analysis

The following visualizations give a glimpse into the summary statistics of the data.

#### Annual damage data frame

I created a data frame that displays the intensity variables of a given year, showing the year, total damages, amount of *recorded* tornadoes, and the mean intensity rating.

```r
annual_damage <- tornado_clean %>%
  group_by(YEAR) %>%
  summarise(
    total_property_damage = sum(DAMAGE_PROPERTY_2025_USD, na.rm = TRUE),
    total_crop_damage     = sum(DAMAGE_CROPS_2025_USD, na.rm = TRUE),
    full_damage_cost      = sum(total_property_damage + total_crop_damage, na.rm = TRUE),
    tornado_count         = n(),
    mean_intensity        = mean(TOR_F_SCALE_NUM, na.rm = TRUE)
  )

annual_damage
```

```text
# A tibble: 76 × 6
    YEAR total_property_damage total_crop_damage full_damage_cost tornado_count
   <dbl>                 <dbl>             <dbl>            <dbl>         <int>
 1  1950               377172.                 0          377172.             2
 2  1951               437649.                 0          437649.             5
 3  1952             66965434.                 0        66965434.            13
 4  1953             37313011.                 0        37313011.            22
 5  1954              7356486.                 0         7356486.            10
# ℹ 66 more rows
# ℹ 1 more variable: mean_intensity <dbl>
```

#### Time trend of damage costs

Annual total tornado damage costs. While most years are characterized by relatively modest losses, several extreme outliers are evident, most notably 2011, which stands out as an anomalously destructive year due to widespread and unusually intense tornado activity in Alabama and across the United States.

```r
ggplot(annual_damage, aes(x = YEAR, y = full_damage_cost)) +
  geom_line() +
  scale_y_continuous(labels = dollar) +
  coord_cartesian(ylim = c(0, 2000000000)) +
  labs(
    title = "Annual Inflation-Adjusted Damage Costs from Tornadoes in Alabama",
    x = "Year",
    y = "Total Damage (2025 USD)"
  ) +
  theme_minimal()
```

#### Damage cost distributions

The distribution of damage cost ranges for each year is highly right-skewed, meaning only a few years experienced catastrophic damage amounts, while the majority of years had relatively low damage. To better visualize the distribution and support regression analysis, the damage values are also shown log-transformed, which reduces the influence of extreme outliers and allows for clearer comparison across typical years.

```r
ggplot(annual_damage, aes(x = full_damage_cost)) +
  geom_histogram(bins = 50) +
  scale_x_continuous(labels = dollar) +
  labs(
    title = "Distribution of Annual Tornado Damage",
    x = "Annual Property Damage (2025 USD)",
    y = "Count"
  ) +
  theme_minimal()

ggplot(annual_damage, aes(x = log(full_damage_cost + 1))) +
  geom_histogram(bins = 40) +
  labs(
    title = "Log-Transformed Distribution of Annual Property Damage",
    x = "Log(Property Damage + 1)",
    y = "Count"
  ) +
  theme_minimal()
```

#### Damage by rating

The relationship between tornado rating and damage cost. Median damage generally increases with tornado intensity, but there is substantial overlap between categories. Lower-rated tornadoes occasionally produce high damage, often due to factors such as population density and infrastructure exposure, while not all high-intensity tornadoes result in extreme damage.

```r
ggplot(tornado_clean %>% filter(DAMAGE_PROPERTY_2025_USD > 0 | DAMAGE_CROPS_2025_USD > 0),
       aes(x = factor(TOR_F_SCALE_NUM), y = DAMAGE_PROPERTY_2025_USD + DAMAGE_CROPS_2025_USD)) +
  geom_boxplot() +
  scale_y_log10(labels = dollar) +
  labs(
    title = "Tornado Damage by F/EF Rating",
    x = "F / EF Rating",
    y = "Property Damage (2025 USD, log scale)"
  ) +
  theme_minimal()
```

Overall summary statistics:

```r
annual_damage %>%
  summarise(
    mean_annual_damage   = dollar(mean(full_damage_cost)),
    median_annual_damage = dollar(median(full_damage_cost)),
    max_annual_damage    = dollar(max(full_damage_cost)),
    mean_tornadoes_per_year = round(mean(tornado_count), 1)
  )
```

```text
# A tibble: 1 × 4
  mean_annual_damage median_annual_damage max_annual_damage
  <chr>              <chr>                <chr>
1 $186,360,199       $22,861,223          $6,318,638,185
# ℹ 1 more variable: mean_tornadoes_per_year <dbl>
```

### Regression

To understand the relationship between tornado characteristics and economic impacts, I used a linear regression model to predict the logarithm of annual inflation-adjusted tornado damage in Alabama from 1950 to 2025. Independent variables included year, mean tornado intensity, and the total number of tornadoes per year. The model was statistically significant overall (p < 0.001), explaining approximately 17% of the variation in annual damage. The results show that tornado frequency is indicative of damage increase — each additional tornado adds an estimated 2.8% increase in annual costs. Mean tornado intensity exhibited a positive but statistically insignificant relationship with damage.

```r
annual_damage <- annual_damage %>%
  mutate(log_full_damage = log(full_damage_cost + 1))

model1 <- lm(
  log_full_damage ~ YEAR + mean_intensity + tornado_count,
  data = annual_damage
)

summary(model1)
```

```text
Call:
lm(formula = log_full_damage ~ YEAR + mean_intensity + tornado_count,
    data = annual_damage)

Residuals:
    Min      1Q  Median      3Q     Max
-5.0781 -0.8708 -0.0940  1.1360  4.8632

Coefficients:
                Estimate Std. Error t value Pr(>|t|)
(Intercept)    84.466867  43.375446   1.947  0.05539 .
YEAR           -0.035168   0.021632  -1.626  0.10837
mean_intensity  0.789721   0.638536   1.237  0.22019
tornado_count   0.027620   0.008666   3.187  0.00213 **
---
Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Residual standard error: 1.893 on 72 degrees of freedom
Multiple R-squared:  0.2073, Adjusted R-squared:  0.1743
F-statistic: 6.277 on 3 and 72 DF,  p-value: 0.0007617
```

#### Regression visualizations

The first plot below shows observed vs. predicted values from the model, with both axes log-scaled to account for outlying years. The second shows the relationship between tornado count and log-adjusted damage costs, with a fitted regression line.

```r
annual_damage <- annual_damage %>%
  mutate(
    predicted_log_damage = predict(
      lm(log_full_damage ~ YEAR + mean_intensity + tornado_count,
         data = annual_damage)
    ),
    predicted_damage = exp(predicted_log_damage)
  )

ggplot(annual_damage, aes(x = full_damage_cost, y = predicted_damage)) +
  geom_point(alpha = 0.7) +
  scale_x_log10(labels = dollar) +
  scale_y_log10(labels = dollar) +
  geom_abline(slope = 1, intercept = 0, linetype = "dashed") +
  labs(
    title = "Observed vs. Predicted Annual Tornado Damage",
    x = "Observed Damage (2025 USD, log scale)",
    y = "Predicted Damage (2025 USD, log scale)"
  ) +
  theme_minimal()

ggplot(annual_damage, aes(x = tornado_count, y = log_full_damage)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", se = TRUE) +
  labs(
    title = "Relationship Between Tornado Frequency and Log Annual Damage",
    x = "Number of Tornadoes per Year",
    y = "Log Annual Damage (2025 USD)"
  ) +
  theme_minimal()
```

### Mann-Kendall test

After researching other climate and hydrology projects, I believed it would be beneficial to run a Mann-Kendall test to determine whether there is a monotonic trend in damage costs from tornadoes over time. Unlike linear regression, the MK test does not assume linearity and is not prone to outliers or extreme years.

The plot below shows annual inflation-adjusted tornado damage on a log-adjusted scale, with a locally weighted smoothing curve — consistent with the Mann-Kendall test, which detects a weak but statistically significant decreasing monotonic trend (tau = –0.175, two-sided p-value = 0.026).

```r
mk_test <- MannKendall(annual_damage$log_full_damage)

ggplot(annual_damage, aes(x = YEAR, y = log_full_damage)) +
  geom_point(alpha = 0.7) +
  geom_smooth(method = "loess", se = TRUE) +
  labs(
    title = "Long-Term Trend in Log-Adjusted Annual Tornado Damage",
    x = "Year",
    y = "Log Annual Damage (2025 USD)"
  ) +
  theme_minimal()

mk_test
```

```text
tau = -0.175, 2-sided pvalue = 0.025815
```

#### Interpretation

The tau value measures the strength and direction of a trend by comparing the relative ordering of values over time. The negative value tells us that a decrease in annual damage slightly outnumbers increases across the study period, while the small magnitude reflects a weak trend rather than a steep decline.

These results suggest that long-term economic impacts from tornadoes in Alabama are not characterized by increasing inflation-adjusted damages over time. While climate change may influence the atmospheric conditions associated with severe storms, the observed damage patterns are likely due to the combined effects of improved forecasting, warning systems, building practices, and emergency response.

### Geospatial visualization

NOAA storm event data provides the starting and ending latitude and longitude for a given tornado, which offered a natural opportunity to create a spatial visualization of tornadic impact on Alabama.

I integrated a GIS component by converting tornado start and end coordinates into spatial line features representing tornado paths. These features were generated in R using the `sf` package and published to ArcGIS Online as a hosted feature layer.

The published web application can be found [here](https://umich.maps.arcgis.com/apps/instant/interactivelegend/index.html?appid=664a29cd8bf74ed798dc1dc6ada1d566), and as a PDF in the project repository.

```r
tornado_clean_filtered <- tornado_clean %>%
  filter(!is.na(START_LAT) & !is.na(START_LON) &
         !is.na(END_LAT) & !is.na(END_LON))

tornado_paths <- tornado_clean_filtered %>%
  rowwise() %>%
  mutate(
    geometry = list(
      st_linestring(
        matrix(
          c(START_LON, START_LAT,
            END_LON,   END_LAT),
          ncol = 2,
          byrow = TRUE
        )
      )
    )
  ) %>%
  st_as_sf(crs = 4326)

print(tornado_paths)
```

```text
Simple feature collection with 2783 features and 20 fields
Geometry type: LINESTRING
Dimension:     XY
Bounding box:  xmin: -88.469 ymin: 30.23 xmax: -84.9419 ymax: 35.02
Geodetic CRS:  WGS 84
```

## Concluding Thoughts

This project applied data-driven methods to evaluate long-term trends in inflation-adjusted tornado damage in Alabama from 1950 to 2025. By integrating historical tornado records with Consumer Price Index data and aggregating individual events to annual summaries, I hoped to determine whether economic impacts from tornadoes have increased over time.

The summary statistics and visualizations showed that tornado damage is extremely skewed by a few years, with a small number of years accounting for a majority of total losses. These skews motivated me to use log transformations to deliver a more comparable analysis across the study period.

The regression model results indicate that annual tornado damage is more associated with event frequency than with intensity or year alone. These findings were reinforced by the Mann-Kendall trend test, which detected a weak but statistically significant decreasing monotonic trend in log-adjusted damage.

These findings highlight the distinction between hazard and impact. Economic damage is not solely a function of storm strength, but also of where tornadoes occur relative to population centers, infrastructure density, land use, and built environment vulnerability.

### Future directions

This study opens several directions for future research: expanding the scope beyond a single state to examine regional or national patterns, incorporating geospatial variables such as population density and proximity to critical infrastructure, and moving from annual aggregation to event-level spatial modeling for finer-scale analysis of how tornado paths intersect with vulnerable areas.
