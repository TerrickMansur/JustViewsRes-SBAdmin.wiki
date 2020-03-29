The Table is a model you would use to represent a set of data in a Table 🤙🏼.

## Model
```Swift
    public struct Table: Codable {
        public let id: String
        public let name: String
        public let columns: [String]
        public let rows: [Row]
        public let actions: [IconedLink]

        // MARK: Component
        public var type: String = "table"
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

The code above ...

