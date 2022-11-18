Writing tests for the frontend can seem like a daunting task at first. Fortunately, we have the great [Vue Testing Library](https://testing-library.com/docs/vue-testing-library/intro) which helps us in writing component tests which are based on real user behaviour. This improves the realism of the test, helps us not get lost in the implementation details and lets us think in terms of real actions on the page.

Vue testing library is the vue specific version of the broader "testing library" project. A good place to start reading about it are the [guiding principles](https://testing-library.com/docs/guiding-principles/).

## Writing tests for a component
Let's say we have the following component:
```vue
<template>
  <div>
    <ApiTextField uri="/something/1a2b3c4d" fieldname="nickname" :label="$tc('components.inputWithConfirmation.nickname')" />
    <v-btn @click="updateValue">{{ $tc('components.inputWithConfirmation.confirm') }}</v-btn>
    <span>{{ value }} (last confirmed on {{ lastChangeAt.format('LT') }})</span>
  </div>
</template>
<script>
export default {
  name: 'InputWithConfirmation',
  props: {
    lastChanged: { type: Object, default: () => this.$date() }
  }
  data() {
    return {
      value: null,
      localLastChange: this.lastChanged,
    }
  },
  methods: {
    updateValue() {
      const newValue = this.api.get('/something/1a2b3c4d').nickname
      this.value = newValue
      this.localLastChange = this.$date()
    }
  }
}
</script>
```

This component...
* Includes Vuetify components (inside ApiTextField)
* Uses translations (for the label)
* Uses day.js (for calculating and displaying the last change date)
* Displays some dynamic content (the value) after clicking a button
* Emits some events (when clicking the button)
* Performs API calls when editing the field value

If you use the `render` function from our `renderWithVuetify.js` helper, the first three points are already solved for you. Let's look at how to solve the other points.

### Testing basic interactions and display
If you don't know where to start writing a test, the _given - when - then_ structure often helps with structuring your thoughts and finding a way to test a feature. In the test, it looks like this:
```js
describe('InputWithConfirmation', () => {
  it('displays the input value after clicking the button', () => {
    // given
    
    // when
    
    // then
    
  })
})
```

In the _given_ section, we fill in any preparation for the test. First, we have to render our component. Let's simulate as if our component was rendered like `<InputWithConfirmation :last-changed="$date(new Date(2018, 8, 18))" />`)
```diff
+import { render } from '@/test/renderWithVuetify.js'
+import InputWithConfirmation from '@/components/InputWithConfirmation.vue'
+import dayjs from '@/common/helpers/dayjs.js'
 describe('InputWithConfirmation', () => {
   it('displays the input value after clicking the button', () => {
     // given
+    render(InputWithConfirmation, {
+      props: {
+        lastChanged: dayjs(new Date(2018, 8, 18)),
+      },
+    })
 
     // when
     
     // then
     
   })
 })
```
See the [Vue Testing Library docs](https://testing-library.com/docs/vue-testing-library/api#rendercomponent-options) for more info on all the available options.

Next, still in the _given_ section, we need to find our button:
```diff
 import { render } from '@/test/renderWithVuetify.js'
 import InputWithConfirmation from '@/components/InputWithConfirmation.vue'
 import dayjs from '@/common/helpers/dayjs.js'
+import { screen } from '@testing-library/vue'
+describe('InputWithConfirmation', async () => {
-describe('InputWithConfirmation', () => {
   it('displays the input value after clicking the button', () => {
     // given
     render(InputWithConfirmation, {
       props: {
         lastChanged: dayjs(new Date(2018, 8, 18)),
       },
     })
+    const button = await screen.findByText('Bestätigen')
 
     // when
     
     // then
     
   })
 })
```
To learn about all the possible ways to find elements on the page, see the corresponding page in the [Vue Testing Library docs](https://testing-library.com/docs/vue-testing-library/cheatsheet#queries).

Note that we write the German translation of the button directly into the test. This is [recommended](https://testing-library.com/docs/example-react-intl/#translated-components-testing-stategy) by the author of Testing Library, because this way, if someone changes the translation, we are forced to have a look at the test and explicitly confirm that the new translation is suitable for our feature.

> TODO continue

## Writing tests for a plain javascript file
When extracting helpers and "business logic" into separate plain javascript files, we write extensive unit tests for these files. The reason is that extracting code into a separate file is often intended to make the code re-usable in multiple places, and so we can benefit a lot from writing good tests for this logic.

For testing plain javascript files, Vue Testing Library is not used. Instead, we write plain Jest unit tests.

Imagine we want to write a unit test for this javascript function (we'll ignore the fact that lodash already provides a much more advanced implementation of such a function for us):
```js
export function kebabToCamelCase(input) {
  function capitalize(word) {
    const lowerCase = word.toLowerCase()
    return lowerCase[0] + word.slice(1)
  }
  return input.split('-').map(word => capitalize(word)).join('')
}
```

Just as for components, with plain javascript files it can also help to follow a _given - when - then_ structure to get started with writing the test.

```js
describe('kebabToCamelCase', () => {
  it('converts kebab to camel case', () => {
    // given
    
    // when
    
    // then
    
  })
})
```

In the _given_ section, we fill in any preparation for the test:
```js
describe('kebabToCamelCase', () => {
  it('converts kebab to camel case', () => {
    // given
    const input = 'abc-123-test'

    // when
    
    // then
    
  })
})
```

In the _when_ section, we perform a (single) action:
```js
import { kebabToCamelCase } from '../stringUtils.js'

describe('kebabToCamelCase', () => {
  it('converts kebab to camel case', () => {
    // given
    const input = 'abc-123-test'

    // when
    const result = kebabToCamelCase(input)

    // then
    
  })
})
```

Finally, in the _then_ section, we make assertions using the `expect` function from jest:
```js
import { kebabToCamelCase } from '../stringUtils.js'

describe('kebabToCamelCase', () => {
  it('converts kebab to camel case', () => {
    // given
    const input = 'abc-123-test'

    // when
    const result = kebabToCamelCase(input)

    // then
    expect(result.length).toBeLessThanOrEqual(input.length)
    expect(result).toBe('abc123Test')
  })
})
```

> TODO continue