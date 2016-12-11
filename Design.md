# Offline Design
For offline and performance purpose we choosed the following design.
![](https://github.com/marclabud/behandlungsjournal/blob/master/docs/Offline%20design.jpg)



# Component Communication
The communication between components are implemented as following:
*     ParentToChild: @Input
*     ChildToParent: @Output
*     AnyToAny: Observable (see MessageService above)

# Component Compositions
We tried to design as much as possible reusable Components. A few of them are combined in Component Compositions:
* [MedicamentDetailComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/medicament/medicament-detail/medicament-detail.component.ts): reused [DauerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/dauer/dauer.component.ts), [HaeufigkeitComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/haeufigkeit/haeufigkeit.component.ts) and [DateTimePickerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/datetime-picker/datetime-picker.component.ts)
* [IndikatorDetailComponent ](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/indikator/indikator-detail/indikator-detail.component.ts): reused [DauerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/dauer/dauer.component.ts), [HaeufigkeitComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/haeufigkeit/haeufigkeit.component.ts) and [DateTimePickerComponent](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/shared/component/datetime-picker/datetime-picker.component.ts)


