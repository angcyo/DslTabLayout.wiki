为了兼容`"androidx.viewpager:viewpager"` 和 `"androidx.viewpager2:viewpager2"`

而又不想在库中强引入这2个库.

所以需要开发者自行转发`onPageScrolled`事件给`DslTabLayout`.

---

原来的方法`setupViewPager(viewPager: ViewPager)`, 改成了`setupViewPager(viewPagerDelegate: ViewPagerDelegate)`

# 兼容ViewPager1

请使用以下的类:

```kotlin
/**
 * 兼容[ViewPager]
 * Email:angcyo@126.com
 * @author angcyo
 * @date 2019/12/14
 */
class ViewPager1Delegate(val viewPager: ViewPager, val dslTabLayout: DslTabLayout) :
    ViewPager.OnPageChangeListener, ViewPagerDelegate {

    init {
        viewPager.addOnPageChangeListener(this)
    }

    override fun onGetCurrentItem(): Int {
        return viewPager.currentItem
    }

    override fun onSetCurrentItem(fromIndex: Int, toIndex: Int) {
        viewPager.setCurrentItem(toIndex, (toIndex - fromIndex).absoluteValue <= 1)
    }

    override fun onPageScrollStateChanged(state: Int) {
        dslTabLayout.onPageScrollStateChanged(state)
    }

    override fun onPageScrolled(position: Int, positionOffset: Float, positionOffsetPixels: Int) {
        dslTabLayout.onPageScrolled(position, positionOffset, positionOffsetPixels)
    }

    override fun onPageSelected(position: Int) {
        dslTabLayout.onPageSelected(position)
    }
}
```

# 兼容ViewPager2

请使用以下的类:

```kotlin
/**
 * 兼容[ViewPager2]
 * Email:angcyo@126.com
 * @author angcyo
 * @date 2019/12/14
 */
class ViewPager2Delegate(val viewPager: ViewPager2, val dslTabLayout: DslTabLayout) :
    ViewPager2.OnPageChangeCallback(), ViewPagerDelegate {

    init {
        viewPager.registerOnPageChangeCallback(this)
    }

    override fun onGetCurrentItem(): Int {
        return viewPager.currentItem
    }

    override fun onSetCurrentItem(fromIndex: Int, toIndex: Int) {
        viewPager.setCurrentItem(toIndex, (toIndex - fromIndex).absoluteValue <= 1)
    }

    override fun onPageScrollStateChanged(state: Int) {
        dslTabLayout.onPageScrollStateChanged(state)
    }

    override fun onPageScrolled(position: Int, positionOffset: Float, positionOffsetPixels: Int) {
        dslTabLayout.onPageScrolled(position, positionOffset, positionOffsetPixels)
    }

    override fun onPageSelected(position: Int) {
        dslTabLayout.onPageSelected(position)
    }
}
```

> 本来想把这2个类打成`library`, 考虑到依赖库的版本冲突的原因, 先搁置以下.
