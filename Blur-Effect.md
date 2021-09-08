毛玻璃效果

![UIBlurEffect .light style](https://upload-images.jianshu.io/upload_images/1929662-48cb43928a544671.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


```Swift
func bulrEffectFunction() {
    let blurEffect: UIBlurEffect = UIBlurEffect.init(style: .light)
    let effectView: UIVisualEffectView = UIVisualEffectView.init(effect: blurEffect)
    effectView.frame = CGRect.init(x: 0, y: 0, width: img_w, height: img_h)
    effectView.alpha = 0.7
    imageView.addSubview(effectView)
}
```