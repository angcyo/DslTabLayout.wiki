`DslTabLayout`点击事件, 由`DslSelector`组件完成.

可以用过`DslTabLayout`的属性`tabLayoutConfig`配置, `tabLayoutConfig`内部已有默认实现赋值, 亦可修改.

`DslTabLayoutConfig`继承`DslSelectorConfig`.

## DslSelectorConfig 配置项

```kotlin
/**
 * Dsl配置项
 * */
open class DslSelectorConfig {

    /**
     * 用来初始化[itemView]的样式
     * [onSelectItemView]
     * */
    var onStyleItemView: (itemView: View, index: Int, select: Boolean) -> Unit =
        { _, _, _ ->

        }

    /**
     * 选中[View]改变回调
     * @param fromView 单选模式下有效, 表示之前选中的[View]
     * @param reselect 是否是重复选择, 只在单选模式下有效
     * */
    var onSelectViewChange: (fromView: View?, selectViewList: List<View>, reselect: Boolean) -> Unit =
        { _, _, _ ->

        }

    /**
     * 选中改变回调
     * [onSelectViewChange]
     * @param fromIndex 单选模式下有效, 表示之前选中的[View], 在可见性[child]列表中的索引
     * */
    var onSelectIndexChange: (fromIndex: Int, selectIndexList: List<Int>, reselect: Boolean) -> Unit =
        { fromIndex, selectList, reselect ->
            "选择:[$fromIndex]->${selectList} reselect:$reselect".logi()
        }

    /**
     * 当需要选中[itemView]时回调, 返回[true]表示拦截默认处理
     * @param itemView 操作的[View]
     * @param index [itemView]在可见性view列表中的索引. 非ViewGroup中的索引
     * @param select 选中 or 取消选中
     * @return true 表示拦截默认处理
     * */
    var onSelectItemView: (itemView: View, index: Int, select: Boolean) -> Boolean =
        { _, _, _ ->
            false
        }
}

```

`onSelectItemView`就是`child`的选中回调.


## DslTabLayoutConfig 配置项

`DslTabLayoutConfig`在`DslSelectorConfig`上, 增加了对`child`的控制.

比如, 颜色配置, 滑动配置等.

具体可以参考源码.
