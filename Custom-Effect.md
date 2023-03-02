## ITEffect

``` kotlin
niftySlider.apply {
    effect = ITEffect(this).apply {
        setStartIcon(R.drawable.icon_font) //the icon for track start position
        setEndIcon(R.drawable.icon_font) //the icon for track end position
        startText = "down" //the text for track start position
        endText = "up" //the text for track end position
        startIconSize = 10.dp //the icon size of the track start position
        endIconSize = 14.dp //the icon size of the track end position
        startTextSize = 12f.dp //the text size of the track start position
        endTextSize = 12f.dp //the text size of the track end position
        startTintList = ColorStateList.valueOf(iconTintColor) //the icon color of the track start position
        endTintList = ColorStateList.valueOf(iconTintColor) //the icon color of the track end position
        startPadding = 12.dp //the start padding of the icon or text
        endPadding = 12.dp //the end padding of the icon or text
    }
``` 


## ColorPickEffect

``` kotlin
val colorEffect = ColorPickEffect(niftySlider).apply {
    //Registers a callback to be invoked when the slider changes(callback color inter value)
    colorValueChangeListener = ColorPickEffect.OnColorValueChangeListener { slider, color, fromUser ->

    }

    //update gradient colors
    updateColors(
        intArrayOf(
            Color.WHITE,
            Color.BLUE,
            Color.BLACK
        )
    )
}

```