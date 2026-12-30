---
name: elementor-widget-dev
description: Build custom Elementor widgets in a plugin - controls, responsive styles, typography, dynamic tags, repeaters, assets and safe rendering - that work with Elementor and Elementor Pro or Pro Elements. Use when asked to create, extend or debug an Elementor widget or an Elementor elements plugin for a site.
---

# Elementor widget development

## Plugin setup

```php
add_action( 'elementor/widgets/register', function ( $widgets_manager ) {
	require_once __DIR__ . '/widgets/class-myp-hero.php';
	$widgets_manager->register( new \MyPlugin\Widgets\Hero() );
} );

add_action( 'elementor/elements/categories_registered', function ( $elements_manager ) {
	$elements_manager->add_category( 'myp', array( 'title' => __( 'My Plugin', 'myp' ), 'icon' => 'fa fa-plug' ) );
} );
```

Load nothing Elementor-specific until Elementor is present: check `did_action( 'elementor/loaded' )` on `plugins_loaded` and show an admin notice if it isn't.

## Widget class

```php
namespace MyPlugin\Widgets;

use Elementor\Widget_Base;
use Elementor\Controls_Manager;
use Elementor\Group_Control_Typography;

class Hero extends Widget_Base {
	public function get_name() { return 'myp-hero'; }
	public function get_title() { return __( 'Hero', 'myp' ); }
	public function get_icon() { return 'eicon-header'; }
	public function get_categories() { return array( 'myp' ); }
	public function get_keywords() { return array( 'hero', 'banner' ); }
	public function get_style_depends() { return array( 'myp-hero' ); }

	protected function register_controls() {
		$this->start_controls_section( 'content', array( 'label' => __( 'Content', 'myp' ) ) );
		$this->add_control( 'title', array(
			'label'   => __( 'Title', 'myp' ),
			'type'    => Controls_Manager::TEXT,
			'default' => __( 'Hello', 'myp' ),
			'dynamic' => array( 'active' => true ),
		) );
		$this->end_controls_section();

		$this->start_controls_section( 'style', array( 'label' => __( 'Title', 'myp' ), 'tab' => Controls_Manager::TAB_STYLE ) );
		$this->add_control( 'color', array(
			'label'     => __( 'Color', 'myp' ),
			'type'      => Controls_Manager::COLOR,
			'selectors' => array( '{{WRAPPER}} .myp-hero__title' => 'color: {{VALUE}};' ),
		) );
		$this->add_group_control( Group_Control_Typography::get_type(), array( 'name' => 'title_typo', 'selector' => '{{WRAPPER}} .myp-hero__title' ) );
		$this->add_responsive_control( 'gap', array(
			'label'      => __( 'Gap', 'myp' ),
			'type'       => Controls_Manager::SLIDER,
			'size_units' => array( 'px', 'em', 'rem' ),
			'selectors'  => array( '{{WRAPPER}} .myp-hero' => 'gap: {{SIZE}}{{UNIT}};' ),
		) );
		$this->end_controls_section();
	}

	protected function render() {
		$s = $this->get_settings_for_display();
		echo '<div class="myp-hero"><h2 class="myp-hero__title">' . esc_html( $s['title'] ) . '</h2></div>';
	}
}
```

## Rules that prevent most bugs
- Styles come from controls with `selectors` and `{{WRAPPER}}`, not inline `style` attributes built in PHP, so responsive values, global colors and fonts work.
- Use `add_responsive_control()` for sizes, spacing and alignment.
- Use `get_settings_for_display()` in `render()` so dynamic tags resolve.
- Escape every setting on output: `esc_html()`, `esc_attr()`, `esc_url()` for links (`$s['link']['url']`), `wp_kses_post()` for WYSIWYG fields. Use `$this->add_link_attributes( 'link', $s['link'] )` for URL controls so target and nofollow are respected.
- Repeaters: `Controls_Manager::REPEATER` with a `\Elementor\Repeater`; give each item a `title_field`.
- Register assets with `wp_register_style` / `wp_register_script` and list them in `get_style_depends()` / `get_script_depends()` so they load only on pages that use the widget.
- Front-end JavaScript must also run in the editor preview: hook `elementorFrontend.hooks.addAction( 'frontend/element_ready/myp-hero.default', fn )`.
- Never change control names after release; saved pages store values by name.
- Class names in markup use a prefix and BEM so theme styles don't collide.
- Don't depend on Elementor Pro classes unless you check `defined( 'ELEMENTOR_PRO_VERSION' )`; Pro Elements defines the same constant.

## Recreating a design
When asked to match a mockup: build the structure with containers (flexbox or grid) in the page, and use custom widgets only for parts the built-in widgets can't do. Measure spacing, sizes and colors from the design, set global colors and fonts first, then check desktop, tablet and mobile breakpoints separately.
