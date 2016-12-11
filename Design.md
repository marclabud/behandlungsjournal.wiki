# Offline Design
For offline and performance purpose we choosed following design.
![](https://github.com/marclabud/behandlungsjournal/blob/master/docs/Offline%20design.jpg)



# Component Communication
The communication between components are implemented as following:
*     ParentToChild: @Input
*     ChildToParent: @Output
*     AnyToAny: Observable (see MessageService above)

