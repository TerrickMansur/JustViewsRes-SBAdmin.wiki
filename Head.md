The head file is the content of the head tag you will find on every HTML page. 

## Attributes

* #### title: String

The title tag of the webpage

* #### publicFilesLocation: String

The location of the vendor folder. This must be a public url.

## Model

```Swift
    public struct Head: Codable {
        let title: String
        let publicFilesLocation: String
        
        public init(title: String, publicFilesLocation: String) {
            self.title = title
            self.publicFilesLocation = publicFilesLocation
        }
    }
```

