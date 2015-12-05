<a name="create" href="Usage#create">#</a> calendar_heatmap.<b>create</b>(<i>options</i>)

Creates a new calendar heatmap using the options specified in the *options* object.



## Available Options

### *Initial*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `data` |  *json* | dataset you want to make a calendar heatmap with | `N/A`
| `day` | *string* | property names in your `data` for strings that can be parsed into dates | `N/A`
| `fill` | *string* | property names in your `data` that should determine the colors of the tiles | `N/A`
| `target` | *string* | DOM location to place the calendar heatmap | `"body"`


### *Data*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `date_format` | *string* | the format of your `day` strings (as used in <a href="https://github.com/mbostock/d3/wiki/Time-Formatting" target="_blank">d3.time.format</a>) | `"%Y-%m-%d"`
| `missing_as_zero` | *boolean* | whether or not to count missing days as 0's or nulls | `false`
| `sunday_start` | *boolean* | whether or not to start weeks on a Sunday or Monday (default) | `false`
| `weekdays_only` | *boolean* | whether or not to only include weekdays | `false`
| `numeric_format` | *string* | how to format numbers when displaying (as used in <a href="https://github.com/mbostock/d3/wiki/Formatting#d3_format" target="_blank">d3.format</a>) | `","`
| `round` | *number* | number of places to round decimals to | `1`


### *Tiles*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `tile_width` |  *number* | width of individual tiles in pixels | `15`
| `tile_height` |  *number* | height of individual tiles in pixels | `14`
| `color_scheme` |  *array* | an array of 5 colors used to generate the linear gradient for the fill color of tiles (see calendar_heatmap.brewer for more details)| `calendar_heatmap.brewer.YlOrBr`
| `missing_color` |  *string* | fill color of tiles for days with missing data | `"#ddd"`
| `stroke_color` |  *string* | stroke color of tiles | `"#fff"`


### *Labels/Legend*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `title` |  *string* | title used for the calendar heatmap | `""`
| `title_size` |  *number* | font size of the title | `18`
| `unselected_color` |  *string* | on tile mouseover, color of text (days of week and month) that is not mousedover | `"#999"`
| `show_tooltip` |  *boolean* | whether or not to show tooltips on tile mouseovers | `true`
| `tooltip_width` |  *number* | width of the tooltip in pixels | `170`
| `show_legend` |  *boolean* | whether or not to show the legend | `true`
| `legend_title` |  *string* | title used for the legend | the string used for `fill`


### *Miscellaneous*

| option |      type      |  description | default |
|----------:|:-------------:|:------|:----------:|
| `accent_color` |  *string* | color used for stroke of mousedover tile and all default text | `"#333"`
