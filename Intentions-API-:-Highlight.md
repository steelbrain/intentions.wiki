Intentions Highlight API allows you to show intentions from your package based on scopes

#### Defining a provider

You'll need to add this in your `package.json`

```js
"providedServices": {
  "intentions:highlight": {
    "versions": {
      "1.0.0": "provideIntentions"
    }
  }
}
```

and you should return a provider object from `provideIntentions` function of your package

__Note:__ You can return more than one providers at once by wrapping them in an array

```js
const colorRegexp = /rgb\(\d+, ?\d+, ?\d+\)|rgba\(\d+, ?\d+, ?\d+, ?\d?\.?\d+\)|rgba\(#[0-9a-fA-F]{3,6}, ?\d?\.?\d+\)|#[0-9a-fA-F]{3,6}/g

const Provider = module.exports = {
  activate: function() {
    console.log('activate')
  },
  provideIntentions: function() {
    // Structure of an provider object
    return {
      grammarScopes: ['source.js'],    // ['*'] also works
      getIntentions({textEditor, visibleRange}) {
        // Note: You can also return a promise
        const matches = []
        const text = textEditor.scanInBufferRange(colorRegexp, visibleRange, function(match) {
          matches.push({
            range: match.range,
            created: Package.intentionCreated
          })
        })
        return matches
      }
    }
  },
  intentionCreated({textEditor, element, marker, matchedText}) {
    element.style.color = matchedText
    element.style.fontWeight = 'bold'
    console.log('intention overlay created')
  }
}
```

The above provider produces this result
![Screenshot](https://cloud.githubusercontent.com/assets/4278113/12878032/0f915ef2-ce3f-11e5-833e-be231abeda12.png)
