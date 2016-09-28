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

The keyword for Visual Budget graphs is `visualbudget`. To be well-formed, this tag additionally requires two attributes: the `vis` attribute and the `data` attribute.


| Attribute | Description |
| --------- | ----------- |
| vis       | Defines the type of visualization to be generated. Possible values are *linegraph*, *bargraph*, *treemap*, *stackedarea*, *piechart*. |
| data      | Describes the data with which to populate the graph. Hierarchical categories are accessed with colons — `DATASET:LEVEL1:LEVEL2:…`, with each of the LEVELs being optional. Examples are provided below. |
