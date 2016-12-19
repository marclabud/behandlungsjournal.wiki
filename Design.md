# Offline and Performance design
For offline mode, performance optimization and component interaction we choosed the following design.
![](https://github.com/marclabud/behandlungsjournal/blob/master/docs/design.jpg)

A generic [ServiceBase](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/service.base.ts) class uses a [Cache](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/cache.ts) which reads data from localStorage. For each REST read request the ServiceBase takes first a lookup in the Cache and if data doesn't exist it's loading data from mongo database and saving data into Cache. Each Business service (e.g. [PatientenService](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/patient/service/patient.service.ts)) is extending the ServiceBase.

For Component interaction we implemented a generic [MessageService](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/service/message/message.service.ts) (using a Observable) to which the most Components (e.g. [PatientenDetailComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/patient/patient-detail/patient-detail.component.ts)) are subscribed.

# Component Communication
The communication between components are implemented as following:
*     ParentToChild: @Input
*     ChildToParent: @Output
*     AnyToAny: Observable (see [MessageService](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/service/message/message.service.ts) above)

# Component Compositions
We tried to design as much as possible reusable Components. A few of them are combined in Component Compositions:
* [MedicamentDetailComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/medicament/medicament-detail/medicament-detail.component.ts): reused [DauerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/dauer/dauer.component.ts), [HaeufigkeitComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/haeufigkeit/haeufigkeit.component.ts) and [DateTimePickerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/datetime-picker/datetime-picker.component.ts)
* [IndikatorDetailComponent ](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/indikator/indikator-detail/indikator-detail.component.ts): reused [DauerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/dauer/dauer.component.ts), [HaeufigkeitComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/haeufigkeit/haeufigkeit.component.ts) and [DateTimePickerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/datetime-picker/datetime-picker.component.ts)


