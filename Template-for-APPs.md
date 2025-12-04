## Document Format
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>

```

## Json Template:
```json
{
  "projects": [
    {
      "name": "",
      "desc": "",
      "img": "",
      "repo": "",
      "app": ""
    },
    {
      "name": "",
      "desc": "",
      "img": "",
      "repo": "",
      "app": ""
    }
  ]
}
```

# Fetch API
```javascript
document.addEventListener("DOMContentLoaded", () => {
    fetch("path")
        .then(response => response.json())
        .then(data => {
            
        })
        .catch(error => console.error("Error:", error));
});
```