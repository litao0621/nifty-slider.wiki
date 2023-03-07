## 1. Modifying sliders attribute

[View attribute doc](https://github.com/litao0621/NiftySlider/wiki/Attribute&Method)

## 2. Customize the thumb drawable

Customize your own thumb drawable like this if you want   
Sample drawable : [`BiliBili Style`](https://github.com/litao0621/NiftySlider/blob/main/simple/src/main/java/com/litao/niftyslider/drawable/BiliBiliDrawable.kt)

## 3. Customize the effects
- You need to use `slider-effect` lib and extends [`BaseEffect`](https://github.com/litao0621/NiftySlider/blob/main/slider-effect/src/main/java/com/litao/slider/effect/BaseEffect.kt) class

``` groovy
    implementation 'io.github.litao0621:nifty-slider-effect:(latest version)'
```
- Extends `BaseEffect` and override the methods.Redraw active track,inactive track,thumb,etc

``` kotlin
    /** Called when a slider's touch event is being started */
    fun onStartTacking(slider: T)

    /** Called when a slider's touch event is being stopped */
    fun onStopTacking(slider: T)

    /** Called when the value of the slider changes  */
    fun onValueChanged(slider: T, value: Float, fromUser: Boolean)

    /** Called before draw inactive track . Return true if the interrupt default draw*/
    fun dispatchDrawInactiveTrackBefore(slider: T, canvas: Canvas, trackRect: RectF, yCenter: Float): Boolean
    /** Called after draw inactive track */
    fun drawInactiveTrackAfter(slider: T, canvas: Canvas, trackRect: RectF, yCenter: Float)

    /** Called before draw active track . Return true if the interrupt default draw*/
    fun dispatchDrawTrackBefore(slider: T, canvas: Canvas, trackRect: RectF, yCenter: Float): Boolean
    /** Called after draw active track */
    fun drawTrackAfter(slider: T, canvas: Canvas, trackRect: RectF, yCenter: Float)

    /** Called before draw thumb drawable . Return true if the interrupt default draw*/
    fun dispatchDrawThumbBefore(slider: T, canvas: Canvas, cx: Float, cy: Float): Boolean
    /** Called after draw thumb drawable */
    fun drawThumbAfter(slider: T, canvas: Canvas, cx: Float, cy: Float)
```
- Here is a completed custom effect example that combines Lottie animation..

[[https://github.com/litao0621/NiftySlider/blob/main/art/lottie_anim_style.gif|width=480px]]    


    
    
[View Sample](https://github.com/litao0621/NiftySlider/blob/main/simple/src/main/java/com/litao/niftyslider/fragment/CustomThumbWithLottieDemoFragment.kt)
<br/>


