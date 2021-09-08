裁剪 CALayer 或 UIView 的部分圆角

![image.png](https://upload-images.jianshu.io/upload_images/1929662-d499771c2b7e47fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

```Swift
/*
  @RoundingCorners: 
      - .topLeft: 左上
      - .topRight: 右上
      - .bottomLeft: 左下
      - .bottomRight: 右下

  @radii: 圆角大小
*/
imageView.corner(byRoundingCorners: [.topLeft, .topRight], radii: 10)
```

扩展实现
```Swift
// CALayer
extension CALayer {
    func corner(byRoundingCorners corners: UIRectCorner, radii: CGFloat) {
        let maskPath = UIBezierPath(roundedRect: self.bounds, byRoundingCorners: corners, cornerRadii: CGSize(width: radii, height: radii))
        let maskLayer = CAShapeLayer()
        maskLayer.frame = self.bounds
        maskLayer.path = maskPath.cgPath
        self.mask = maskLayer
    }
}

// UIView
extension UIView {
    func corner(byRoundingCorners corners: UIRectCorner, radii: CGFloat) {
        self.layer.corner(byRoundingCorners: corners, radii: radii)
    }
}
```
