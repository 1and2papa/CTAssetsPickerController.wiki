## It is an experimental feature

If you do not like the default grid view layout, you can implement a custom [`UICollectionViewLayout`](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewLayout_class/) object and set it to the picker by implementing `assetsPickerController:collectionViewLayoutForContentSize:traitCollection:` in the delegate.

In the custom layout object, you can dynamically return different item size, item spacing based on the content size and trait collection of the view controller. You may refer to the default layout object [`CTAssetsGridViewLayout.m`](https://github.com/chiunam/CTAssetsPickerController/blob/master/CTAssetsPickerController/CTAssetsGridViewLayout.m) for such implementation concept.

Theoretically this picker supports layout other than 'grid' view. (e.g. waterfall layout in the "Activity" of iOS's Photos app). Unfortunately I have no time to try it. If your app uses other layout, I am happy to see the result. Please also open an [issue](https://github.com/chiunam/CTAssetsPickerController/issues) if you encounter any difficulties on doing so. 