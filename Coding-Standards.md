# Coding Standards
Initial dumping ground for ideas around coding standards

## Import Statements
* should be sorted in alphabetical order and the from statement should start at column 49
```typescript
import { IComponentMetaData }                   from '../../../components/interfaces/ComponentMetaDataInterfaces';
import { IRouteBeforeNavigationCheck }          from '../../../router/interfaces/NavigationCheckInterfaces';
import BaseEditPage                             from '@/componentsBusinessGui/base/BaseEditPage';
import Component                                from "vue-class-component";
import ContractListener                         from '@/repositories/contracts/ContractListener';
```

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