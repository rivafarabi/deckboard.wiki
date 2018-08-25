Using the friendly JavaScript, you can build your own button with your own functions. 

## Extensions List
_Coming soon_

## Install
**Note: Make sure Node installed on your computer**
- Clone or download the extension repository and place them in _C:\Users\{user-name}\deckboard_
- Run `npm install` in the extension folder
- Launch Deckboard
- The extension will be listed on _Extensions_ tab in _Settings_ modal

## Write an extension
**Note: Make sure Node installed on your computer**
- Create a NodeJS project inside _extensions_ folder located in _C:\Users\{user-name}\deckboard_
- Run `npm i deckboard-extension-kit`
```
+-- deckboard
    +-- extensions
        +-- {your-extension}
            +-- node_modules
            +-- index.js
            +-- package.json
```

- In `index.js`, export `new DeckboardExtension()` with something like below.

```javascript
const { DeckboardExtension, extensionLog, INPUT_METHOD } = require("..")

const selections = {
  label: 'Do Something', // Action lookup label
  value: 'study', // Action lookup value
  icon: 'book', // FontAwesome icon
  color: '#8E44AD', // Button's default color
  inputs: [
    {
      type: INPUT_METHOD.INPUT_SELECT, // Create a drop down selection field
      label: 'Subject', // Input fields label
      ref: 'subject', // Field's reference name that can be used in execute function
      items: [ // Array of drop down items
        { 
          value: 'math',
          label: 'Mathematics'
        },
        {
          value: 'biology',
          label: 'Biology'
        }
      ]
    }, {
      type: INPUT_METHOD.INPUT_TEXT,
      label: 'Additional Note',
      ref: 'note'
    }
  ]
} 

const execute = (action, args) => {
  switch (category) {
    case "study":
      doStudy(args.subject, args.note);
      break;
    default:
      doNothing();
      break;
  }
};

function doStudy(activity, options) {
  extensionLog('info', `I did  ${activity}. ${options ? 'Notes: ' + options : ''}`)
}

function doNothing() {
  extensionlog('info', 'I did nothing...')
}

const myExtension = new DeckboardExtension("Example Extension", selections, execute);
module.exports = myExtension
````

