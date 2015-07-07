To manually setup this control to your project, please follow the steps below:-

1. Add the picker and dependency repositories

    ````bash
    # Add picker as submodule
    $ git submodule add http://github.com/chiunam/CTAssetsPickerController
    # Add PureLayout as submodule
    $ git submodule add https://github.com/smileyborg/PureLayout 
    ````

2. Create resource bundle

    ````bash
    $ cd CTAssetsPickerController
    $ ./create_bundle.sh
    ````

    It will create a resource bundle in `CTAssetsPickerController/CTAssetsPickerController.bundle`.

    *You will have to run this script to create a resource bundle every time you update this library.*

3. Add the following files/folders into your project and targets:-
    1. CTAssetsPickerController/CTAssetsPickerController/* (except **Resources** folder)
    2. PureLayout/PureLayout/PureLayout/*

4. Add `Photos.framework` to your project.