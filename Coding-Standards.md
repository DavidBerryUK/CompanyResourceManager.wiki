# Initial dumping ground for ideas around coding standards

## Import Statements
* should be sorted in alphabetical order and the from statement should start at column 49
```typescript
import { IComponentMetaData }                   from '../../../components/interfaces/ComponentMetaDataInterfaces';
import { IRouteBeforeNavigationCheck }          from '../../../router/interfaces/NavigationCheckInterfaces';
import BaseEditPage                             from '@/componentsBusinessGui/base/BaseEditPage';
import Component                                from "vue-class-component";
import ContractListener                         from '@/repositories/contracts/ContractListener';
```

## API
* Use asynchronous programming
* Validate methods parameters immediately, validating against nulls and appropriate values
* Use swagger  (https://swagger.io/)

## .Vue files
* Should not contain any code blocks, very small portions of inline code are acceptable, but preference should be given to moving code into a function
* Should not contain any style info

```html
<template>
  <db-element-page>
    <db-element-title :iconCss="`${ComponentIconConstants.AboutIcon}`">This is an about page</db-element-title>
  </db-element-page>
</template>


<script lang="ts" src='./AboutPage.ts'></script>
<style lang="stylus" scoped src='./AboutPage.styl'></style>

```

## Class Names
* Any classes for models should be suffixed with the word Model, e.g. PersonModel, AccountModel

## Model Usage
### Controllers
* Must only use Rest models, they should never use Database Entity Models
### Services
* Must only return Rest models or specific Service Models
* May assess Database Entity Models, but never return them
### Database Project
* Does not contain any model definition classes
* May only reference Database Entity Models

## Parameter Validation
The parameters to any public method should be validated for invalid values. This ensures that errors are raised early. Raising errors early provides clarity in the event of a application failure.

```c
        public async Task<BaseItemResponse<PersonExtended>> Update(Guid personId, PersonExtended person)
        {
            //
            // Validate Input Parameters
            //
            if (personId == Guid.Empty)
            {
                throw new ArgumentException($"{nameof(personId)} can not be blank");
            }

            if (person == null)
            {
                throw new ArgumentNullException(nameof(person));
            }
```