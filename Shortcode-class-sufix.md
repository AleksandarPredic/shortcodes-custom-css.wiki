Shortcode class sufix will add some sufix after class name or even new class. You can use this if you need hover on some element. In that case you need two elements with the same shortcode_element and one of them should have shortcode_class_sufix :hover.

```
array(            
	"param_name" => "text_color",
	'shortcode_element' => '.team-member__info h3',
	'property' => 'color',
),
array(            
	"param_name" => "text_color_hov",
	'shortcode_class_sufix' => ':hover',
	'shortcode_element' => '.team-member__info h3',
	'property' => 'color',
),
)
) );
```