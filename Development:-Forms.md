# Forms
Forms are build modell-driven with ReactiveFormsModule

## Setup
app.module.ts
````typescript
import { ReactiveFormsModule } from '@angular/forms';

@NgModule({
...
imports: [
 ReactiveFormsModule,
...
````
component mycomponent

mycomponent.component.ts

````typescript
import {FormGroup,FormControl, FormBuilder, Validators} from "@angular/forms";
```` 

## conventions
* Use Formbuilder to init Form

````typescript
export class mycomponent implements OnInit {
  public myComponentForm: FormGroup;

...
constructor(private _formbuilder: FormBuilder) {
...
ngOnInit() {
    this.myComponentForm = this._formbuilder.group({
```` 
Init Validators in Formbuilder example password is required
````typescript
...
password: ['',[<any>Validators.required]]
...
```` 
* All validation is done in Components not in HTML.
No required in .html
