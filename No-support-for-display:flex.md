Some values need prefixing. Most notably `display: flex`, but also `cursor: zoom-in;`.
[Old versions of React didn't support these very well](https://github.com/facebook/react/issues/2020),
and [after React 15, not at all](https://github.com/facebook/react/issues/6467).

I have removed the broken half-support of this feature, and now emit a warning
when setting these values. My best idea at the time is to use a plain old css
rule + class name for this edge case.

Something like this:

```css
.flex {
  display: -webkit-box;
  display:-moz-box;
  display:-ms-flexbox;
  display:-webkit-flex;
  display:flex
}
```

And then use the className `flex` along with other inline styles.