Detailing the available/default options used in calendar_heatmap.create :

### *Initial*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `data` |  *json* | dataset you want to make a calendar heatmap with | N/A
| `date_var` | *string* | property names in your `data` for strings that can be parsed into dates | N/A
| `fill_var` | *string* | property names in your `data` that should determine the colors of the tiles | N/A
| `target` | *string* | DOM location to place the calendar heatmap | `"body"`


### *Data*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `date_format` | *string* | the format of your `date_var` strings (as used in <a href="https://github.com/mbostock/d3/wiki/Time-Formatting" target="_blank">d3.time.format</a>) | `"%Y-%m-%d"`
| `missing_as_zero` | *boolean* | whether or not to count missing days as 0's or nulls | `false`
| `sunday_start` | *boolean* | whether or not to start weeks on a Sunday or Monday (default) | `false`
| `weekdays_only` | *boolean* | whether or not to only include weekdays | `false`
| `numeric_format` | *string* | how to format numbers when displaying (as used in <a href="https://github.com/mbostock/d3/wiki/Formatting#d3_format" target="_blank">d3.format</a>) | `","`
| `round` | *number* | number of places to round decimals to | `1`
| `fill_extent` | *array* | a custom array of 2 values used for the color scale, representing the minimum and maximum extremes for the scale (useful for scaling across multiple heatmaps) | `null`


### *Tiles*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `tile_width` |  *number* | width of individual tiles in pixels | `15`
| `tile_height` |  *number* | height of individual tiles in pixels | `14`
| `color_scheme` | *color_ramps object* or *array* | one of the palette objects available in `calendar_heatmap.color_ramps` or a custom array of color strings used to generate the color scale and fill color of tiles | `calendar_heatmap.color_ramps.YlOrBr`
| `num_colors` |  *number* | number of colors to use in the color scale (interpolated if `discrete_scale` is `false`) | `color_scheme.length` if `color_scheme` is an array, otherwise the maximum number of colors available in the specified color_ramps palette
| `missing_color` |  *string* | fill color of tiles for days with missing data | `"#ddd"`
| `stroke_color` |  *string* | stroke color of tiles | `"#fff"`
| `discrete_scale` |  *boolean* | whether to use a discrete (<a href="https://github.com/mbostock/d3/wiki/Quantitative-Scales#quantize-scales" target="_blank">quantize</a>) or linear (default) color scale | `false`
| `on_click` |  *function* | an optional callback triggered for the tile that is clicked | `null`

### *Labels/Legend*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `title` |  *string* | title used for the calendar heatmap | `""`
| `title_size` |  *number* | font size of the title | `18`
| `unselected_color` |  *string* | on tile mouseover, color of text (days of week and month) that is not mousedover | `"#999"`
| `abbr_weekdays` |  *boolean* | whether or not to abbreviate weekdays | `false`
| `show_tooltip` |  *boolean* | whether or not to show tooltips on tile mouseovers | `true`
| `tooltip_width` |  *number* | width of the tooltip in pixels | `170`
| `simple_tooltip` |  *boolean* | whether to use simple or "smart" (default) tooltips | `false`
| `show_legend` |  *boolean* | whether or not to show the legend | `true`
| `legend_title` |  *string* | title used for the legend | the string used for `fill_var`


### *Miscellaneous*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `accent_color` |  *string* | color used for stroke of mousedover tile and all default text | `"#333"`
| `show_toggle` |  *boolean* | whether or not to show the layout toggle button | `true`
| `margin_top` |  *numeric* | margin above the tile area | `50`
| `margin_bottom` |  *numeric* | margin below the tile area | `10`
| `margin_left` |  *numeric* | margin to the left of the tile area | `40` with abbreviated weekdays, `80` without
| `margin_right` |  *numeric* | margin to the right of the tile area | `10`
