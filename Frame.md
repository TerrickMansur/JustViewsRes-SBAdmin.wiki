The frame if the a blank page that would only include the SideMenu and the header.

## Model
```Swift
struct JustViews.SBAdmin.Frame { 
    let contentTitle: String
    let copyrigthText: String
}
```

## Screenshot

![Frame leaf file screenshot](https://raw.githubusercontent.com/wiki/TerrickMansur/JustViewsRes-SBAdmin/images/frame.png)

## Usage

```Swift
    func index(_ req: Request) throws -> Future<View> {
        
        let frame = JustViews.SBAdmin.Frame(
            contentTitle: "Dashboard", copyrightText: "Copyright © Your Website 2019")

        let dashboard = Dashboard(frame: frame)
        return try req.view().render("home", ["page": dashboard])
    }
```

The code above shows controller function that will render a `View`. The first line is creates the `JustViews.SBAdmin.Frame` object with the required attributes. The second line create the page object, in this case the `Dashboard` page. Please look at the `JustView` README usage section [here](https://github.com/TerrickMansur/JustViews/blob/master/README.md) for explanation.

