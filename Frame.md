The frame if the a blank page that would only include the SideMenu and the header.

## Model
```Swift
    public struct Frame: Codable {
        let head: Head
        let contentTitle: String
        let copyrightText: String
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
        return try req.view().render("dashboard", ["page": dashboard])
    }
```

The code above shows a controller function that will render a `View`, in the case, the dashboard page. The first line creates the `JustViews.SBAdmin.Frame` object with the required attributes. The second line create the page object, in this case the `Dashboard` page. Please look at the `JustView` README usage section [here](https://github.com/TerrickMansur/JustViews/blob/master/README.md) for explanation. Once the frame the page is created, you can render it. 

