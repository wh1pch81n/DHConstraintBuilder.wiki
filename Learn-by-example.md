The following are examples showing the NSLayoutConstraint way followed by the DHConstraintBuilder way.

## Add constraints between views:
### Default padding

> NSLayoutConstraint

```
let viewDict = ["button" : button_vf, "redView" : redView_vf]
view_vf.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:[button]-[redView]" , options: NSLayoutFormatOptions(rawValue: 0), metrics: nil, views: viewDict))		
```

>  DHConstraintBuilder 

```
view_vf.addConstraints(button ^-^ redView).H 
```

### specific padding amount

> NSLayoutConstraint

```
let viewDict = ["button" : button_vf, "redView" : redView_vf]
view_vf.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:[button]-8-[redView]" , options: NSLayoutFormatOptions(rawValue: 0), metrics: nil, views: viewDict))		
```

> DHConstraintBuilder

```
view_vf.addConstraints(button ^-^ 8 ^-^ redView).H
```

## Add Constraints to a specific view
### width: 50 height: 30

> NSLayoutConstraint

```
let viewDict = ["button" : button]
view_vf.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:[button(50)]" 
   , options: NSLayoutFormatOptions(rawValue: 0)
   , metrics: nil, views: viewDict))
view_vf.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:[button(30)]" 
   , options: NSLayoutFormatOptions(rawValue: 0)
   , metrics: nil, views: viewDict))		
```

> DHConstraintBuilder

```
button.addConstraints(button.lengthEqual(to: 50)).H
button.addConstraints(button.lengthEqual(to: 30)).V
```