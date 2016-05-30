android listview 开发中经常会遇到的一个问题是设置了setOnItemClickListener但实际点击时却无法触发，造成这种情况的原因是自定义的Item中存在诸如ImageButton，Button，CheckBox等子控件，这些子控件在一些情况下会将焦点获取到，导致父节点绑定的事件无法触发，此时可以通过设置item view顶部xml节点的属性descendantFocusability来解决，设置为android:descendantFocusability="blocksDescendants"。

打开View源码可以看到descendantFocusability的调用，关键方法是：
~~~~
private boolean hasAncestorThatBlocksDescendantFocus() {
        final boolean focusableInTouchMode = isFocusableInTouchMode();
        ViewParent ancestor = mParent;
        while (ancestor instanceof ViewGroup) {
            final ViewGroup vgAncestor = (ViewGroup) ancestor;
            if (vgAncestor.getDescendantFocusability() == ViewGroup.FOCUS_BLOCK_DESCENDANTS
                    || (!focusableInTouchMode && vgAncestor.shouldBlockFocusForTouchscreen())) {
                return true;
            } else {
                ancestor = vgAncestor.getParent();
            }
        }
        return false;
    }
~~~~
当设置为blocksDescendants是，会返回ture，再往上追溯
![](https://github.com/liuxiaocong/programming/blob/master/1.1.png)
会将requestFocus()的返回值设置为false，这个时候就可以回去我们较为熟悉的代码onTouchEvent里寻找requestFocus()的调用了
![](https://github.com/liuxiaocong/programming/blob/master/1.2.png)
当requestFocus()返回false时，可以保证在MotionEvent.ACTION_UP时，该节点click事件的调用(通过执行performClick())方法