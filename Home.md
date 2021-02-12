# Components

## Skeleton

### Functional

The main file of the functional part of a component is an `index.tsx` file with this skeleton code:

```typescript
import React, { FunctionComponent } from 'react';

import {
 getTestId,
 getId,
 getClass,
} from 'lowClass';

export const myExampleComponentName = 'my-example';

export type Props {
  testId?: string;
  id?: string;
}

const MyExample: FunctionComponent<Props> = props => {
  const { id, testId } = props;

  const myExampleClass = getClass(myExampleComponentName);
  const myExampleId = getId(myExampleComponentName, id);
  const myExampleTestId= getTestId(myExampleComponentName, testId);

  return ();
};

export default MyExample;
```

## Classes

Components should have at least a root component class.

### getClass

To build classes we have the `getClass` helper in `helpers/components`, which accepts two parameters:

#### componentName

```
componentName: string
```

A simple component name string.

#### classProperties

```
type ClassBooleanProperty = {
 state: boolean | undefined;
 class: string;
};
```

```
type ClassProperties = {
 boolean?: Array<ClassBooleanProperty | undefined>;
 add?: Array<string>;
 concat?: Array<string>;
};
```

Thanks to the `classProperties` object, `getClass` **becomes a powerful tool for composing classes**.

##### boolean

Add a class to the string `r2d2-componentName` between depending on a state.

This is *useful for setting class modifiers* that depend on some component state.

**Example**

*State is true*

```typescript
const componentName = 'example';
const isActive = true,
const componentNameClass = getClass(
    componentName,
    {
        add:
            [
                {
                    class: 'active',
                    state:  isActive
                }
           ]
       }
);

console.log(componentNameClass)
// "r2d2-example active"
```

*State is false*

```typescript
const componentName = 'example';
const isActive = false,
const componentNameClass = getClass(
    componentName,
    {
        add:
            [
                {
                    class: 'active',
                    state:  isActive
                }
           ]
       }
);

console.log(componentNameClass)
// "r2d2-example"
```

##### add

Add a class to the string `r2d2-componentName` with white space.

**Example**

```typescript
const componentName = 'example';
const componentNameClass = getClass(componentName, {add: ['big']})

console.log(componentNameClass)
// "r2d2-example big"
```

this is *useful to set class modifiers* that depend on component  props

**Example**

```typescript
// user has a prop size in component that has 3 posible values
// big, medium, small


const componentName = 'example';

// If we set add into the root class with this prop we could have 3
// diferent values for the classes
const componentNameClass = getClass(componentName, {add: [size]})

console.log(componentNameClass)
 // "r2d2-example big"
 // "r2d2-example medium"
 // "r2d2-example small"
```

This situation could be covered with the following styles structure:

```scss
$example-component-name: "example";

$example-component: get-component-uuid($example-component-name);

.#{$example-component} {
    // common example styles

    .big {
        // common exampe big styles
    }

    .medium {
        // common exampe medium styles
    }

    .small {
        // common exampe small styles
    }
}
```

##### concat

Concat a string to the string `r2d2-componentName` with  `-`

**Example**

```typescript
const componentName = 'menu';

const componentNameClass = getClass(componentName, {concat: ['item']})

console.log(componentNameClass)
// "r2d2-menun-item"
```

This is helpful for creating classes for our component's internal nodes.

This situation could be covered with the following styles structure:

```scss
$example-component-name: "menu";

$example-component: get-component-uuid($example-component-name);

.#{$example-component} {
    // common menu styles

    &-item {
        // common exampe menu item styles
    }
}
```

##### ~~text~~

Text is deprecated, try not to use it. **You can use add** to recreate the same functionality.

### Create a component's root class

All components should have a root component class, which can be created with the `getClass` function and the  `componentName`.

```jsx
import React, { FunctionComponent } from 'react';

import { getTestClass,} from 'helpers/components';

export const aComponentName = 'component-A';

export interface IProps {
    testId?: string;
}

const A: FunctionComponent = props => {
    const { testId } = props;
    const aComponentClass= getClass(aComponentName);

    return (
        <div className={aComponentClass}>
            // component markup
        </div>
    );
};

export default A;
```

### Create classes for a component's internal nodes

For this you can use the `getClass` function with the `concat` option:

```jsx
import React, { FunctionComponent } from 'react';

import { getTestClass,} from 'helpers/components';

export const componentName = 'menu';

export interface IProps {
 testId?: string;
}

const Menu: FunctionComponent = props => {
 const { testId } = props;
 const componentClass= getClass(componentName);
 const componentItemClass= getClass(componentName, { concat: ['item']});

 return (
     <ul className={componentClass}>
         <li className={componentItemClass}>Item 1</li>
         <li className={componentItemClass}>Item 2</li>
         <li className={componentItemClass}>Item 3</li>
         <li className={componentItemClass}>Item 4</li>
     </ul>
 );
};

export default Menu;
```

## Test id

A `data-testid` parameter allows us to query the DOM using [ByTestId](https://testing-library.com/docs/dom-testing-library/api-queries#bytestid) queries, and it provides a unique identifier for _e2e_ tests.

**There should be a `data-testid` parameter at least in the component's root tag .**

```jsx
<div data-testid="component-name">
    // component code
</div>
```

### Building the  test id parameter

#### Component root test id

To illustrate how test id parameters are build, here's a simple example:

```jsx
import React, { FunctionComponent } from 'react';

import {
 getTestId,
} from 'helpers/components';

export const myComponentName = 'my-conponent';

export interface IProps {
  testId?: string;
}

const MyComponent: FunctionComponent<IProps> = props => {
  const { testId } = props;

  const myComponentNameTestId= getTestId(myComponentName, testId);

  return (
      <div data-testid={myComponentNameTestId}>
        // component code
      </div>
  );
};

export default MyComponent;
```

The `getTestId` helper allows us to generata a unique test id string, by prefixing a namespace.

#### getTestId

```typescript
export const getTestId = (componentName: string, componentTestId?: string): string => {
  let testId = `${prefix}-${componentName}`;

  if (componentTestId) {
    testId += `-${componentTestId}`;
  }

  return testId;
};
```

You only need:

##### componentName

The component name in order to be a domain in this string started by our component name.

##### componentTestId

An optional test id suffix that all components should receive as a prop. With this suffix we can customize our component test id within a given context.

 for example

```text
+---------------------------------------------------------------+
|                                                               |
|                                                               |
|      ComponentA                                               |
|                                                               |
|                                                               |
|                                                               |
|                                                               |
|                                                               |
|                                                               |
|                                                               |
|                                                               |
|       +--------------------------------+                      |
|       |                                |                      |
|       |   ComponentB                   |                      |
|       |                                |                      |
|       |                                |                      |
|       |                                |                      |
|       +--------------------------------+                      |
+---------------------------------------------------------------+
```

We have a `ComponentB` inside  `ComponentA`.

Test id for ComponentA should be built with

```jsx
const componentATestId= getTestId('component-A', testId);
```

which will give us

```textile
"r2d2-component-A"
```

If we pass this string  `componentATestId` as the `testId` prop of ComponentB `testId`:

```jsx
import React, { FunctionComponent } from 'react';

import {
 getTestId,
} from 'helpers/components';
import B from '../B';

export const aComponentName = 'component-A';

export interface IProps {
 testId?: string;
}

const A: FunctionComponent<IProps> = props => {
 const { testId } = props;
 const aComponentTestId= getTestId(aComponentName, testId);

 return (
   <div data-testid={aComponentTestId}>
     <B testId={aComponentTestId} />
   </div>
 );
};

export default A;
```

and we build the test id for ComponentB

```jsx
import React, { FunctionComponent } from 'react';

import {
 getTestId,
} from 'helpers/components';

export const bComponentName = 'component-B';

export interface IProps {
 testId?: string;
}

const B: FunctionComponent<IProps> = props => {
 const { testId } = props;
 const bComponentTestId= getTestId(bComponentName, testId);

 return (
    <div data-testid={bComponentTestId}>
       // component B markup
    </div>
 );
};

export default B;
```

we could say that

```jsx
const bComponentTestId= getTestId(bComponentName, testId);
```

generates this output

```
"r2d2-component-B-r2d2-component-A"
```

Where `r2d2-component-B` its the component id itself,  and `r2d2-component-A` is its context (because it's located inside component-A).

So finally, we have ComponentA and ComponentB with their correct, unique test id attributes:

```text
+----------------------------------------------------------+
|Framework r2d2 lib                                        |
|"r2d2"                                                    |
|                                                          |
|    +--------------------------------------------------+  |
|    |                                                  |  |
|    |                                                  |  |
|    |      ComponentA                                  |  |
|    |      "r2d2-component-A"                          |  |
|    |                                                  |  |
|    |                                                  |  |
|    |                                                  |  |
|    |                                                  |  |
|    |                                                  |  |
|    |                                                  |  |
|    |                                                  |  |
|    |        +--------------------------------------+  |  |
|    |        |                                      |  |  |
|    |        |  ComponentB                          |  |  |
|    |        | "r2d2-component-B-r2d2-component-A"  |  |  |
|    |        |                                      |  |  |
|    |        +--------------------------------------+  |  |
|    |                                                  |  |
|    +--------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

#### Component root test id

What  if we need to  test a component's internal node? We need to attach a `data-testid` attribute, but how do we build it?

Imagine  we have a ComponentA with a footer section that we need to test

```jsx
import React, { FunctionComponent } from 'react';

import {
 getTestId,
} from 'helpers/components';

export const aComponentName = 'component-A';

export interface IProps {
 testId?: string;
}

const A: FunctionComponent<IProps> = props => {
 const { testId } = props;
 const aComponentTestId= getTestId(aComponentName, testId);

 return (
    <div data-testid={aComponentTestId}>
       // ... some other sections
       <footer>
         <p>my footer</p>
       </footer>
    </div>
 );
};

export default A;
```

To build the internal test id we could:

```jsx
const aComponentFooterTestId= `${aComponentTestId}-${FOOTER_DOM_KEY}`;
```

so that

```jsx
import React, { FunctionComponent } from 'react';

import {
 getTestId,
} from 'helpers/components';

export const aComponentName = 'component-A';

export FOOTER_DOM_KEY = 'footer';

export interface IProps {
 testId?: string;
}

const A: FunctionComponent<IProps> = props => {
 const { testId } = props;
 const aComponentTestId= getTestId(aComponentName, testId);
 const aComponentFooterTestId= `${aComponentTestId}-${FOOTER_DOM_KEY}`;

 return (
    <div data-testid={aComponentTestId}>
       // ... some other sections
       <footer data-testid={aComponentFooterTestId}>
          <p>my footer</p>
       </footer>
    </div>
 );
};

export default A;
```