###  List of Used advanced Angular Features

## Nested Components in [Feature Dauer] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/shared/component/dauer)
Feature Dauer uses the components

import {**BhjDatepickerComponent**} from '../bhj-datepicker/bhj-datepicker.component';

import {**Ng2DatetimePickerModule**} from '../datetime-picker/NG2DatetimePicker.module';


It os possible with nested Components to change the Datepicker-Component without changing the used Dauer Component.

Best Styling Strategie for nested Components has to be found. Best-Practice is simple base Styling in Component.


##Routing with combined [Guard Service] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/shared/service/guard) and [Auth Service](https://github.com/marclabud/behandlungsjournal/tree/master/src/app/shared/service/auth)
 to protect the components

All components are protected when called by url (bookmarking), Auth Service is JW-Token based.

##Feature Moduls with @NgModule
[Feature Medikament] (https://github.com/marclabud/behandlungsjournal/blob/master/src/app/medicament/medicament.module.ts)

##Template Driven Forms with FormsModule
[Patient-Detail] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/patient/patient-detail)

##Model Driven Forms with ReactiveFormsModule
Universal [Search-Component] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/shared/component/search) used in Patient-Search

## Tests with Angular Testbed for testing Component Creation
Run with ng test

## Component Interaction
Parent to child and child to Parent in [Feature Dauer] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/shared/component/dauer)

Any to Any Communication with Services in [Patient-Menü] (https://github.com/marclabud/behandlungsjournal/tree/master/src/app/patient) as Observable and
[Behandlungsjournal]((https://github.com/marclabud/behandlungsjournal/tree/master/src/app/bhjournal/bhjournal-view) as Observer
