The Visual Budget WordPress Plugin produces visualizations of data uploaded through the plugin's interface. Visualizations are specified using WordPress's own shortcode syntax. This document provides a detailed specification of how to produce visualizations in this way.

The plugin also offers a form-based tool, whose input values are ultimately converted to shortcodes to be pasted into a WordPress post or page.

## WordPress Shortcodes

Visualizations are embedded in WordPress posts or pages via shortcodes, which are translated into iframes.

For example, when the Visual Budget plugin is installed, the shortcode

    [visualbudget vis=linegraph data=expenses:schools:utilities time=2002-2016]

gets translated into the HTML code

    <iframe src='[PLUGIN_URL]/vis.php?vis=linegraph&data=expenses:schools:utilities&time=2002-2016'></iframe>

For information about shortcodes, see the [WordPress Codex](https://codex.wordpress.org/Shortcode).

## Using Visual Budget shortcodes

The keyword for Visual Budget graphs is `visualbudget`. To be well-formed, this tag additionally requires two attributes: the `vis` attribute and the `data` attribute. Other attributes are optional.


| Attribute | Description |
| --------- | ----------- |
| vis (required)      | Defines the type of visualization to be generated. Possible values are *linegraph*, *bargraph*, *treemap*, *stackedarea*, *piechart*. |
| data (required)     | Describes the data with which to populate the graph. Hierarchical categories are accessed with colons — `DATASET:LEVEL1:LEVEL2:…`, with each of the LEVELs being optional. Examples are provided below. |
| time | A date or date range. A single date is required for visualizations that don't span time (e.g. a treemap), whereas a range is required for visualizations that illustrate a variable over time (e.g. a line graph). By default, the full time range of the data is used for visualizations like line graphs, and the last year available is used for visualizations like treemaps. |
| format | The way to format the data. For example, a percentage may be formatted as for `%i\%`. The default value is `$%i`, for money in USD. |
| filters | A comma-separated list of filters. |

## Examples

#### 1. Treemap
    [visualbudget vis=treemap data=expenses time=2015]
Produces a treemap of expenses in 2015. (Note that "expenses" is the name of the dataset as defined in the plugin dashboard.)


#### 2. Bad request
    [visualbudget vis=treemap data=expenses,revenues time=2015]
Throws an error since a treemap can only visualize one dataset.

#### 3. Line graph
    [visualbudget vis=linegraph data=expenses,revenues,funds]
Produces a line graph with three lines (expenses, revenues, and funds) during the default time range.

#### 4. Line graph of ratio
    [visualbudget vis=linegraph data=revenues:taxes/revenues time=2002-2012]
Produces a line graph of the ratio of taxes to total revenue during the period 2002–2012.

#### 5. Stacked area graph
    [visualbudget vis=stackedarea data=funds]
Produces a stacked area graph of funds during the default time range.

#### 6. Double bar graph
    [visualbudget vis=bargraph data=expenses,revenues]
Produces a double bar graph comparing the breakdown of expenses and revenues.
