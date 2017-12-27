## 1. Map new shortcode

To add your shortcode to the Visual Composer content elements list, vc_map() function should be called with an array of special attributes describing your shortcode. $params Associative array holds instructions for Visual Composer and is used in "mapping" process. In params array we have only one element as array with list of params.

```
<?php
/*
 * Map new shortcode
 */

vc_map( array(
    "name" => esc_html__("Shortcode name", "text-domain"),
    "base" => "team_member_creative",
    "weight" => 11,
    "content_element" => true,
    "category" => esc_html__("Category name", 'text-domain'),
    "icon" =>  plugins_url('assets/icon.png', __FILE__),
    "params" => array(
        array(
            "type" => "colorpicker",
            "class" => "",
            "heading" => esc_html__( "Overlay background", "text-domain" ),
            "param_name" => "overlay_background",
            "value" => 'transparent',
            "description" => esc_html__( "Choose background color for overlay.", "text-domain" )
        ),
        array(
            "type" => "colorpicker",
            "class" => "",
            "heading" => esc_html__( "Text color", "text-domain" ),
            "param_name" => "text_color",
            "value" => '#222',
            "description" => esc_html__( "Choose text color for name.", "text-domain" )
        ),        
        array(
            "type" => "colorpicker",
            "class" => "",
            "heading" => esc_html__( "Hover text color", "text-domain" ),
            "param_name" => "text_color_hov",
            "value" => '#222',
            "description" => esc_html__( "Choose hover text color for name.", "text-domain" )
        ),
	 )
) );

```
## 2. Custom css
