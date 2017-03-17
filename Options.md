## Options
You have the following options that you can change for the script itself.

### Constructors
The construction of the Object can be achieved in a couple of ways.

1. Default construction: `new Section()`
2. Manual formatting construction: `new Section(null,false);`
3. Custom profile constructor: `new Section("profileName");`
4. Custom profile constructor with manual formatting: `new Sextion("profileName",false)`

### Properties
Although I do not recommend doing this, you have the access to objects parameters directly as I did not take the effort to hide them. I don't believe its necessary to do so for properties. Here they are:
* section.profile_name = null; (pulls value from constructor but constructor defaults at null for this value)

If null: will format all _section class elements that do not have the attribute data-section-profile present.
Else If data-section-profile="profileName": Will only format elements that have _section class and the specific profile name.
This property essentially allows you to create multiple instances of this object and specify which elements the specific instance will apply to. The "null" profile is the default and will use all remaining _section classes.
**Note:** You can use the data-section-profile attribute as a selector in your CSS to format the specific sections differently. Examples: 
1. Section Selector: `[data-section-profile="profileName"]`.
2. Section Title Selector: `[data-section-profile="profileName"]>.section_title`
3. Section Content Selector: `[data-section-profile="profileName"]>.section_content`
**Warning**: If you change this value after instantiation (if the auto gen is false), you will want to force regenerate the code. Ideally you would not do this. Hence this property has no setters.

* section.default_title = "Section"

If _section_title did not exist in _section, it will be generated and this will be the default string passed into its innerHTML
* section.start_closed = true

If this is false, the page will have all its sections in an expanded view rather than collapsed.
* section.title_hover = true

This variable determines if the hover animation should be applied. By default, I have added a simple one, but you may want to disable it if you wish to use styles for it. Or you may want to apply other javascript based hover animation.
* section.animate = true

This enables the animation of expansion and collapse. You can disable this for performance, preference or in favour for CSS-based animation. Other javascript animations would be possible too, but, you should then start the formatting process manually by disabling its auto call. Disable auto call: `var section = new Section(false);`. Call the formatting process: `section.generate();`. _Note that DOM has to be loaded before this can do anything. I recommend allowing the class to do its thing automatically and use update() method to add new changes or run generate() when you know you have DOM in a state you want._
* section.animation_timer_delay = 10

This specifies how often an animation frame will be called. It is defaulted to 10ms and I would not really lower the number much. Use with caution. I recommend using a setter if there is a desire to adjust this number.
* section.animation_timer_chunks = 20

Timer chunks are frames the animation will try to use. This should not be lower than 1. It will max out at the heights pixel count. This is also a property you should not change directly. Please use a setter.
* section.title_bg_default = "inherit"

This property will change the initial title background color. By default it will inherit its parents. I recommend using the setters.
* section.title_bg_hover = "rgba(240,240,240,1.0)"

This property is the same as title_bg_default with the exception that it will be applied upon ":hover".
* section.user_select = true

This property allows or disallows user selection (selecting the text) of the title. By default, I do not let users select the title as it looks bad when toggling.

### Methods

### Setters
* instance.setDefaultTitle(string title);
* instance.setTitleUserSelect(boolean enable);
* instance.setStartingClosed(boolean enable);
* instance.setHover(boolean enable);
* instance.setAnimation(boolean enable);
* instance.setTimerDelay(number delay);
* instance.setTimerChunks(number chunks);
* instance.setTitleDefaultBGinRGBA(number red, number green, number blue, number alpha);
* instance.setTitleHoverBGinRGBA(number red, number green, number blue, number alpha);
* instance.setTitleDefaultBG(value);
* instabce.setTitleHoverBG(value);

### Getters