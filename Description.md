This code will help you make custom css for Visual Composer shortcodes. It can be used to avoid using inline styles and do it the proper WP way. 

You'll parse params and generate custom css for each marked param. After that will be created unique class to target only one shortcode of all instances. After that shortcode info and map params will separate just map params that have 'shortcode_element' and get param value. At the end custom css for that param for this instance of shortcode will be generated.

```
/**
 * Start parsing params and generating custom css for each marked param
 */
foreach ( $parsed_shortcodes as $shortcode_order_id => $parse_shortcode ) {

  // We need unique class to target only one shortcode of all instances
  $unique_css_class = '.' . self::generate_shortcode_class( $shortcode_tag, __CLASS__ );

  /**
   * Now when we have shortcode info and map params lets separate just map params that have 'shortcode_element'
   */
   foreach ( $shortcode_params as $param ) {
     if ( ! isset( $param['shortcode_element'] ) && empty( $param['shortcode_element'] ) ) {
       continue;
     }

     /**
      * Get param value
      */
      $attr = '';
      preg_match( '/' . $param['param_name'] . '="(.*?)"/', $parse_shortcode, $attr );

      if ( ! isset( $attr[1] ) || empty( $attr[1] ) ) {
        continue;
      }

      // If user set alpha param convert value to rgba
      $attr[1] = isset( $param['alpha'] ) && !empty( $param['alpha'] ) ? $this->hex2rgba( $attr[1], $param['alpha'] ) : $attr[1];
      // If usr set important param, add it to value
      $value = isset( $param['important'] ) && $param['important'] ? $attr[1] . ' !important' : $attr[1];
      // If user set shortcode class sufix
      $sufix = isset( $param['shortcode_class_sufix'] ) && ! empty( $param['shortcode_class_sufix'] ) ? $param['shortcode_class_sufix'] : '';

      /**
       * Generate custom css for that param for this instance of shortcode
       */
       $css[] = $unique_css_class . sanitize_text_field( $sufix ) . ' ' . sanitize_text_field( $param['shortcode_element'] ) . '{' . sanitize_text_field( $param['property'] ) . ':' . esc_attr( $value ) . ';}';

   }
}
```