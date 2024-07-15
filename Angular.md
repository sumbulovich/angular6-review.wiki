<!-- MarkdownTOC levels="1, 2" autolink="true" 

- [Terminal Commands](#terminal-commands)
  - [Start](#start)
  - [Install node libraries files](#install-node-libraries-files)
  - [Angular CLI](#angular-cli)
  - [Firebase](#firebase)
  - [Angular 6 RxJS compatibility](#angular-6-rxjs-compatibility)
- [Components](#components)
  - [Structure](#structure)
  - [Components selector](#components-selector)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Data Binding](#data-binding)
  - [Property & Event Binding](#property--event-binding)
  - [Class & Style Binding](#class--style-binding)
- [Component Interaction](#component-interaction)
  - [@Input](#input)
  - [@Output](#output)
  - [ng-content](#ng-content)
- [Local references](#local-references)
  - [@ViewChild](#viewchild)
  - [@ViewChildren](#viewchildren)
  - [@ContentChild](#contentchild)
  - [@ContentChildren](#contentchildren)
- [Structural Directives](#structural-directives)
  - [ngIf](#ngif)
  - [ngFor](#ngfor)
  - [ngSwith](#ngswith)
- [Angular Templates](#angular-templates)
  - [ng-container](#ng-container)
  - [ng-template](#ng-template)
  - [ngTemplateOutlet](#ngtemplateoutlet)
  - [ngTemplateOutletContext](#ngtemplateoutletcontext)
- [Attribute Directives](#attribute-directives)
  - [HostListener](#hostlistener)
  - [Binding to Directive Properties](#binding-to-directive-properties)
  - [Custom Structural Directive](#custom-structural-directive)
- [Services](#services)
  - [Using Services in other Services](#using-services-in-other-services)
  - [Using Services for Components Comunication](#using-services-for-components-comunication)
- [Routing](#routing)
  - [Routing links](#routing-links)
  - [Routing links from relative path](#routing-links-from-relative-path)
  - [Styling actived routerLinks](#styling-actived-routerlinks)
  - [Route Query parameters](#route-query-parameters)
  - [Fetching Route Query Parameters from url](#fetching-route-query-parameters-from-url)
  - [Preserve Query Parameters from parent component](#preserve-query-parameters-from-parent-component)
  - [Child Routes](#child-routes)
  - [Move Routing to routing file configuration](#move-routing-to-routing-file-configuration)
  - [Guards](#guards)
  - [Passing data to a Route](#passing-data-to-a-route)
  - [Compatibility with old browsers in real aplication](#compatibility-with-old-browsers-in-real-aplication)
- [Observables](#observables)
  - [Subjects](#subjects)
- [Forms](#forms)
  - [Template-Driving Forms](#template-driving-forms)
  - [Reactive Forms](#reactive-forms)
  - [Setting and Patching Values](#setting-and-patching-values)
- [Pipes](#pipes)
  - [Custom Pipes](#custom-pipes)
- [HTTP](#http)
  - [User Authentication](#user-authentication)
- [Feature Module](#feature-module)
  - [Routing on Feature Modules](#routing-on-feature-modules)
- [Animations](#animations)
  - [Advanced Transitions](#advanced-transitions)
  - [Enter and Leave Transitions](#enter-and-leave-transitions)
  - [Keyframes](#keyframes)
  - [Grouping Transitions](#grouping-transitions)
  - [Animation Callbacks](#animation-callbacks)
- [Unit Testing](#unit-testing)
  - [Service Dependencies](#service-dependencies)
  - [Simulating Async Tasks](#simulating-async-tasks)
  - [Isolated Tests](#isolated-tests)
- [Angular 6](#angular-6)
  - [Updates](#updates)
  - [Deprecations and Removals](#deprecations-and-removals)
  - [New approaches](#new-approaches)
  - [Angular Elements](#angular-elements)
- [Typescript 6](#typescript-6)
  - [Types](#types)
  - [Classes](#classes)
  - [Interface](#interface)
  - [Modules](#modules)
- [External Links](#external-links)

<!-- /MarkdownTOC -->

# Terminal Commands
## Start
### 1. Clone a project
`git clone  https://github.com/angular/quickstart  project-title`

### 2. Install dependencies
`npm install`
Use `--save-dev`option for development only dependency.

### 3. Run a project
`npm start`

### 4. Deploy
Create a `/dist` folder with the deployed app.  
`npm run build --prod`    
If the app run on the root domain.
> index.html
```html
<base href="/">
```
If the app run on a nasted path (`example.com/my-app`).
> index.html
```html
<base href="/my-app">
```

## Install node libraries files
### Bootstrap 
_version 3.x_
`npm install bootstrap`

_version 4.x_
`npm install bootstrap@next`

> angular-cli.json
```json
"styles": [
  "styles.scss",
  "../node_modules/bootstrap/dist/css/bootstrap.min.css"
]
```

### Foundation
`npm install foundation-sites`

### Add styles and scripts path
> angular-cli.json
```json
"styles": [
   "../node_modules/foundation-sites/dist/foundation-flex.css",
   "styles.scss"
],
"scripts": [
   "../node_modules/foundation-sites/vendor/jquery/dist/jquery.min.js",
   "../node_modules/foundation-sites/dist/foundation.min.js"
],
```


## Angular CLI
It is a tool that makes it easy to create an Angular application.

### Install Angular CLI globaly
`npm install -g angular-cli`

### New project
`ng new <project-title>`

Add `--style=scss` to set **SCSS** Preprocessor integration.
Add `--routing true` to create a project with routin on app component: **app-rouring.module.ts**.

It will overwrite the following comands `npm run [script]`.
> package.json
```json
"scripts": {
  "ng": "ng",
  "start": "ng serve",
  "build": "ng build --prod",
  "test": "ng test",
  "lint": "ng lint",
  "e2e": "ng e2e"
}
```

### Generates
To generate in specific folder: `ng generate [element] ./folder-name/element-name`.
`--flat` puts the file in src/app instead of its own folder.
`--module=app` tells the CLI to register it in the imports array of the AppModule.
`--inline-style=true``--inline-template=true` when it's generating a component, doesn't creates the _.css_ and _.html_ files and configure the _.ts_ as inline configuration.
`--spec=false` doen't create a _.spec_ file when it's generating something.

* **Generate Component**
`ng generate component <component-name>`

* **Generate Service**
`ng generate service <service-name>`

* **Generate Class**
`ng generate class <class-name>`

* **Generate Directive**
`ng generate directive <directive-name>`

* **Generate Module**
`ng generate module <module-name>`
Add `--routing` to generate a module with routing. More info: [Link1](http://academia-binaria.com/enrutado-con-angular2-el-nuevo-spa/), [Link2](https://coursetro.com/posts/code/19/Angular-2-Router-&-Navigation-Tutorial)

* **Generate Guard**
`ng generate guard <guard-name>`

* **Generate Pipe**
`ng generate pipe <pipe-name>`

### Build
`ng build`

Angular offers two ways to compile your application:
1. **Just-in-Time (JIT)**, which compiles your app in the browser at runtime. JIT compilation is the default when you run the build-only or the build-and-serve-locally CLI commands: `ng build` and `ng serve`.
2. **Ahead-of-Time (AOT)**, which compiles your app at build time. For AOT compilation, append the `--aot` flags to the commands: `ng build --aot` and `ng serve -aot`. The `--prod` meta-flag compiles with AOT by default: `ng build --prod`.

### Add
`ng add <npm-package>`

Install the npm package and configures the project. Use `ng add @angular/material` to install and set up Angular Material package in your projects.


## Firebase
### Install SDK
`npm install --save firebase`

### Deploy Angular App to Firebase Hosting
`https://angularfirebase.com/lessons/deploying-an-angular-app-to-firebase/`


## Angular 6 RxJS compatibility
The breaking change of Angular 6 is related with RxJS library, that it is used for Observables.
**rxjs-compat** package can be installed to main the old code working with the new RxJS 6 version.
`npm install --save rxjs-compat`

# Components
Every element of a component it is encapsulated with an attribute like `p[_ngcontent-c2]`. This encapsulation makes the component's style only affect itself. To remove the encapsulation, it must be added:
```typeScript 
@Component({
encapsulation: ViewEncapsulation.None
})
```


## Structure
* **Import**: it allows to import exported members.
```typeScript
import { Component } from '@angular/core';
```

* **Component Decorator**: the properties and values inside of it are the metadata.
```typeScript
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
```

* **Export**: it allows to other modules import this component by `import { MyAppComponent } from './path.to.component';`.
```typeScript
export class AppComponent {
  title = 'app works!';
}
```


### Inline HTML and CSS
```typeScript
@Component({
  selector: 'app-root',
  template: `
  <h1>Hello world</h1>
  <p>{{ title }}</p>
  `,
  styles: ['p { font-weight: bold; }']
})
``` 


## Components selector
> app.module.ts
```typeScript
import { HeaderComponent } from './header/header.component';
import { FooterComponent } from './footer/footer.component';

@NgModule({
  declarations: [
    AppComponent,
    HeaderComponent,
    FooterComponent
  ],...
``` 
> app.component.html
```html
<app-header></app-header>
<h1>{{ title }}</h1>
<app-footer></app-footer>
``` 

### Components select by element
> app.component.ts
```typeScript
@Component({
  selector: 'app-footer'
})
``` 
> app.component.html
```html
<app-footer></app-footer>
``` 

### Components select by attribute
> app.component.ts
```typeScript
@Component({
  selector: '[app-footer]'
})
``` 
> app.component.html
```html
<div app-footer></div app-footer>
``` 

### Components select by class
> app.component.ts
```typeScript
@Component({
  selector: '.app-footer'
})
``` 
> app.component.html
```html
<div class="app-footer"></div>
``` 

# Lifecycle Hooks
* **ngOnChanges**: called after a bound input property changes
* **ngOnInit**: called once the component is initialized (after constructor)
* **ngDoCheck**: called during every change detection run
* **ngAfterContentInit**: called aftyer content (ng-content) has been projected into view
* **ngAfterViewInit**: called after the component view (and child views) has been initialized
* **ngAfterViewChecked**: called every time the view (and child views) has been checked
* **ngOnDestroy**: called once the component is about to be destroyed

# Data Binding
## Property & Event Binding
* `[property]="expression"`: set property of an element to the value of expression
* `(event)="statement"`: execute statement when event occurred
* `[(property)]="expression"`: create two-way binding with expression. 
```html
<p>{{ data }} {{ getData() }}</p>
<img [src]="imageUrl" src="{{ imageUrl }}" bind-src="imageUrl">
<input [value]="var?.property"> // It sets property value if "var" exist
<button (event)="myMethod()">
<input [(ngModel)]="twoWayBinding"> <p>{{ twoWayBinding }}</p>
``` 

### _Example_
```typeScript
@Component({
  ...
  template: `
    <img [src]="imageUrl" (click)="myMethod($event)>  
    <input (keyup)='userInput($event)'>
    <p>{{myType}}</p>
  `
})

export class AppComponent  { 
  imageUrl = "https://...";
  myType = '';
  myMethod(event:any) { 
    console.log(event); 
  } 
  userInput(event:string){
    this.myType = event.target.value;
  }
}
```


## Class & Style Binding
* `[class.special]="condition"`: add special CSS class to element when it is truthy.
* `[style.color]="expression"`: set color CSS property to the value of expression.
```html
<div
class="className {{ var }}"
[class]="'className ' + (array.length > 1 ? 'ifClassName' : 'elseClassName')"
[class.extraclass]="array.length > 1"
[ngClass]="array.length > 1 ? 'ifClassName' : 'elseClassName'"
[ngClass]="{ 'className': array.length > 1 }"
ngClass.xs="className"
></div>
```
```html
<div
style="color: {{ var }}"
[style]="'color: ' + (array.length > 1 ? '#fff' : '#000')"
[style.color]="#fff"
[ngStyle]="{'color': array.length > 1 ? '#fff' : '#000'}"
[ngStyle]="{ 'color': getRandomColor(), 'font-size': font_size"
></div>
```

### _Examples_
* **_Example 1_**
```typeScript
@Component({
  template: `
    <button class="my-btn" [class.extraclass]="someProperty">Call to Action</button>
    <button class="my-btn" [style.border]="someProperty ? '5px solid yellow' : none">Call to Action</button>
    <button class="my-btn" [ngClass]="setClasses()">Call to Action</button>
    <button class="my-btn" [ngStyle]="setStyles()">Call to Action</button>
  `,
  styles: [`
    .my-btn { font-size: 1.7em; }
    .extraclass { background: black; color: white; }
    .anotherclass { font-weight: bold; }
  `]
})

export class AppComponent  { 
  someProperty = true;
  anotherProperty = true;

  setClasses() {
    let classes = {
      extraclass: this.someProperty,
      anotherclass: this.anotherProperty
    }
    return classes;
  }
  setStyles() {
    let styles = {
      'font-style': this.someProperty ? 'italic' : 'normal',
      'font-weight': this.anotherProperty ? 'bold' : 'normal'
    }
    return styles;
  }
}
```

* **_Example 2_**
```html
<ul class="list-group">
  <li class="list-group-item"
    *ngFor="let number of numbers"
    [ngClass]="{odd: number % 2 !== 0}"
    [ngStyle]="{background: number % 2 !== 0 ? 'yellow' : 'transparent'}"
  >
    {{ number }}
  </li>
</ul>
```


# Component Interaction
## @Input
Binds properties from parent component to its child components. It use **Onew-Way Data Binding** expresion: `[property]="expression"`.

### _Example_
> app.component.ts
```html
export class AppComponent {
    parentVar = 'Hello World !';
}
```
> app.component.html
```html
<h1>Message</h1>
<app-child [childVar]="parentVar"></app-child>
```
> child.component.ts
```typeScript
import { Input } from '@angular/core';
export class childComponent {
  @Input() childVar;
  @Input( 'childVar' ) alias;
}
```
> child.component.html
```html
{{ childVar }} {{ alias }}
```


## @Output
Binds events from child components to their parent component. It use **Event Binding** expresion (`(event)="statement"`) and **Event Emitters**.

### _Example_
> child.component.ts
```typeScript
import { Output } from '@angular/core';
export class childComponent {
  @Output() eventEmit1 = new EventEmitter();
  @Output( 'alias' ) eventEmit2 = new EventEmitter();
} 
ngOnInit() {
  this.eventEmit1.emit( 'nameInput' );
}
function2( nameInput: string ) {
  this.eventEmit2.emit( nameInput );
}
```
> app.component.html
```html
<app-child
  ( eventEmit1 )="fn1( $event )"
  ( alias )="fn2( $event )"
></app-child>
```
> app.component.ts
```typeScript
name1, name2: String;
fn1( eventData: string ) {
  this.name1: eventData;
}
fn2( eventData: string ) {
  this.name2: eventData;
}
```

## ng-content 
It gets the content data, inside a component call, in the child componets.

### _Example_
> app.component.html
```html
<app-child> 
  <p>Cotent to project from parent</p>
  <span ngProjectAs="icon">❤</span>
  <input type="text" />
</app-child>
```
> child.component.html
```html
<ng-content>Default value</ng-content> <!--<p>Cotent to project from parent</p>-->
<ng-content select="icon"></ng-content> <!--<span>❤</span>-->
<ng-content select="input"></ng-content> <!--<input type="text" /> -->
```



# Local references
Local references makes a reference to its element (only accessible in the template, no typeScrip file).
> app.component.html
```html
<input #referenceName>
<p>{{ referenceName }}</p>
<button (click)="functionName(referenceName: HTMLInputElement)">
```
> app.component.html
```html
<button (click)="filePicker.click()">Click</button>
<input type="file" #filePicker>
```

## @ViewChild
Makes accessible a local reference or children components to typeScrip code
> app.component.ts
```typeScript
@ViewChild( 'localRef' ) varName: ElementRef; 
@ViewChild( ChildComponent ) childComponent: ChildComponent;
@ViewChild( DirectiveName ) directiveName: DirectiveName
viewChild: string;
ngAfterViewInit() {
  this.viewChild = this.varName.nativeElement.innerText;
}
```

## @ViewChildren
Makes accessible a local reference or children components, in multiple elements, to typeScrip code.
```typeScript
@ViewChildren( 'localRef' ) arrayName: QueryList<ElementRef>; 
@ViewChildren( ChildComponent ) childArray: QueryList<ChildComponent>;
@ViewChildren( DirectiveName ) directiveArray: QueryList<DirectiveName>
ngAfterViewInit() {
  this.arrayName.forEach( item => console.log( item.nativeElement.value ) );
}
```

## @ContentChild
Gets access to ng-content of a local reference in other component.
> app.component.html
```html
<app-child> 
  <p #localRef>Hello World!</p>
</app-child>
```
> child.component.ts
```typeScript
@ContentChild( 'localRef' ) varName: ElementRef;
contentChild: string;
ngOnInit() {
  this.contentChild = this.varName.nativeElement.innerText;
}
```

## @ContentChildren
Gets access to ng-content of a local reference, in multiple elements, in other component.
> child.component.ts
```typeScript
@ContentChildren( 'localRef' ) arrayName: QueryList<ElementRef>; 
contentChild: string;
ngOnInit() {
  this.arrayName.forEach( item => console.log( item.nativeElement.innerText ) );
}
```



# Structural Directives
## ngIf
`*ngIf="condition; else condition2"`


## ngFor
`*ngFor="let element of elements; let i = index"`


## ngSwith
```html
<div [ngSwitch]="10">
  <p *ngSwitchCase="1">Value is 1</p>
  <p *ngSwitchCase="10">Value is 10</p>
  <p *ngSwitchCase="100">Value is 100</p>
</div>
```


# Angular Templates
## ng-container
It is used in order to apply a structural directive to a section of the page, without having to create an extra element.
```html
<ng-container *ngIf="lessons">
    <div class="lesson" *ngFor="let lesson of lessons">...</div>
</ng-container>
```


## ng-template
It is a template that only be shown if the condition approve it

### _Example_
Loading only will shown when lessons is false
```html
<div *ngIf="lessons; else loading">...</div>
<ng-template #loading>
    <div>Loading...</div>
</ng-template>
```
What is happening under the hood
```html
<ng-template [ngIf]="lessons" [ngIfElse]="loading">
   <div class="lessons-list">...</div>
</ng-template>
<ng-template #loading>
    <div>Loading...</div>
</ng-template>
```


## ngTemplateOutlet
To take the template itself and instantiate it anywhere and anytimes on the page.
```html
<ng-container *ngTemplateOutlet="loading"></ng-container>
<ng-template #loading>
    <div>Loading...</div>
</ng-template>
```

## ngTemplateOutletContext
> app.component.ts
```typeScript
contextExp = {
  $implicit: 'context value 1', // By default
  contextVal2: 'context value 2',
  contextVal3: 'context value 3'
};
```
> app.component.html
```html
<ng-container *ngTemplateOutlet="template3; context: contextExp"></ng-container>
<ng-template #template3 let-contextVar1 let-contextVar2="contextVal2" let-contextVar3="contextVal3">
  <ul>
    <li>{{ contextVar1 }}</li>
    <li>{{ contextVar2 }}</li>
    <li>{{ contextVar3 }}</li>
  </ul>
</ng-template>
```



# Attribute Directives
It changes the appearance or behavior of a DOM element.
### _Example_
> highlight.directive.ts
```typeScript
export class Highlight implements OnInit {
  constructor(private elementRef: ElementRef) {}

  ngOnInit() {
    this.elementRef.nativeElement.style.backgroundColor = 'green';
  }
}
```
With **Render2**
> highlight.directive.ts
```typeScript
export class Highlight implements OnInit {
  constructor(private elementRef: ElementRef, private renderer: Renderer2) { }

  ngOnInit() {
    this.renderer.setStyle(this.elementRef.nativeElement, 'background-color',  'green');
  }
}
```
With **@HostBinding**
> highlight.directive.ts
```typeScript
export class Highlight {
  @HostBinding('style.backgroundColor') backgroundColor: string;

  ngOnInit() {
    this.backgroundColor = 'green';
  }
}
```

>app.component.html
```html
<p appHighlight>Highlight text</p>
```


## HostListener
To Listen Host Events
```typeScript
@HostListener('mouseenter') mouseover(eventData: Event) {
    this.backgroundColor = 'blue';
}
@HostListener('mouseleave') mouseleave(eventData: Event) {
  this.backgroundColor = 'green';
}
```

### _Example_
> dropdown.directive.ts
```typeScript
@Directive({
  selector: '[appDropdown]'
})
export class DropdownDirective {
  @HostBinding('class.open') isOpen: boolean = false;

  @HostListener('click') toggleOpen() {
    this.isOpen = !this.isOpen;
  }
}
```
> app.component.html
```html
<li class="dropdown" appDropdown>...</li>
```


## Binding to Directive Properties

### _Example_
> highlight.directive.ts
```typeScript
@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective implements OnInit {
  @Input() highlightColor: string = 'blue';
}
```
> app.component.html
```html
<p appHighlight [highlightColor]="'red'">Style me with directives</p>
```
Or
```html
<p appHighlight highlightColor="red">Style me with directives</p>
```


## Custom Structural Directive
### _Example_
> unless.directive.ts
```typeScript
@Directive({
  selector: '[appUnless]'
})
export class UnlessDirective {
  
  constructor(private templateRef: TemplateRef<any>, private vcRef: ViewContainerRef) { }

  @Input() set appUnless(condition: boolean) {
    if (!condition) {
      this.vcRef.createEmbeddedView(this.templateRef);
    } else {
      this.vcRef.clear();
    }
  }
}
```

> app.component.html
```html
<div *appUnless="toogleVar">Hello</div>
```

> app.component.ts
```typeScript
toogleVar: boolean
toggle(){
  toogleVar = !toogleVar;
}
```



# Services
* Import services within the *components*, only access to this component.
> app.component.ts
```typeScript
import { ExampleService } from './example.service';
@Component({
  providers: [ExampleService]
})
export class AppComponent { 
  constructor(private _exampleService: ExampleService) {}

  ngOnInit() {
    this._exampleService.someMethod();
  }
}
```

* Import services within the *module*, access to all components.
> app.module.ts
```typeScript
import { ExampleService } from './example.service';
@NgModule({
  providers: [ExampleService]
})
```


## Using Services in other Services
> service-name.service.ts
```typeScript
import { Name2Service } from './name2.service';
@Injectable()
export class ServiceName {
  constructor(private name2Service: Name2Service) {}
}
```

Since Angular6.0, the preferred way to create a singleton service is using `@Injectable({ providedIn: 'root' }) on the service intead using providers on components or modules. This tells Angular to provide the service in the application root and makes the services tree-shakable.


## Using Services for Components Comunication
Using **Event Emitters** for comunication between emiter and listener component. 
> status.service.ts
```typeScript
statusUpdated = new EventEmitter<string>()
```
> name1.component.ts
```typeScript
constructor(private statusService: StatusService) {
  this.statusService.statusUpdated.emit(status);
}
```
> name2.component.ts
```typeScript
constructor(private statusService: StatusService) {
  this.statusService.statusUpdated.subscribe(
    (status: string) => alert('New Status:' + status)
  )
}
```


# Routing
> app.module.ts
```typeScript
const appRoutes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home',  component: HomeComponent },
  { path: 'users', component: UsersComponent },
  { path: 'users/:id', component: UserComponent }
  { path: 'not-found', component: PageNotFoundComponent },
  { path: '**', redirectTo: '/not-found' },
]
@NgModule({
  ...
  imports: [
    ...
    RouterModule.forRoot(appRoutes)
  ],
  ...
})
```
> app.component.html
```html
<router-outlet></router-outlet>
```


## Routing links

### By Html
Use `state` object to pass data between rutes
> app.component.html
```html
<a routerLink="/users" [state]="{customData: data}">Users</a>
```
### By Function
> app.component.ts
```typeScript
constructor(private router: Router) { }
onLoadUsers() {
  this.router.navigate(['/users'], { state: { customData: data } });
}
```
#### Reading the State
> child.component.ts
```typeScript
constructor( private router: Router ) {
  const navigationState = this.router.getCurrentNavigation().extras.state;
  this.data = navigationState ? navigationState.customData : '';
}
```

## Routing links from relative path
> users.component.ts
```typeScript
constructor(private router: Router, private route: ActivatedRoute) { }
onLoadUser() {
  this.router.navigate(['user'], {relativeTo: this.route}); //.../users/user
}
```


## Styling actived routerLinks
> app.component.html
```typeScript
<li #rla="routerLinkActive" [disabled]="rla.isActive"><a routerLink="/">Home</a></li>
<li routerAactiveLinkActive="active"><a routerLink="/users">Users</a></li>
```

To set an attribute unstead a class
> app.component.html
```typeScript
<li routerAactiveLinkActive="active" [routerLinkActiveOptions]="{exact: true}"><a routerLink="/">Home</a></li>
<li routerAactiveLinkActive="active"><a routerLink="/users">Users</a></li>
```

## Route Query parameters
> URL
`https://.../users/5/edit?allowEdit=1#loading`

### By Html
> app.component.html
```html
<a [routerLink]="['/users', 5, 'edit']"
   [queryParams]="{allowEdit: '1'}"
   [fragment]="'loading'">Edit</a>
```

### By Function
> app.component.ts
```typeScript
constructor(private route: ActivatedRoute) { }
onLoadUsers(id: number) {
  this.router.navigate(['/users', id, 'edit'], {queryParams: {allowEdit: '1'}, fragment: 'loading'});
}
```
> user.component.ts
```typeScript
export class UserComponent implements OnInit {
  user: {id: number};
  constructor(private route: ActivatedRoute) { }
  ngOnInit() {
    console.log(this.route.snapshot.params['id']);
    console.log(this.route.snapshot.queryParams);
    console.log(this.route.snapshot.fragment);
  }
}
```


## Fetching Route Query Parameters from url
> app.module.ts
```typeScript
const appRoutes: Routes = [
  { path: 'users/:id', component: UserComponent }
];
```

> app.component.html
```html
<a [routerLink]="['/users', 5]></a>
```

> user.component.ts
```typeScript
export class UserComponent implements OnInit {
  user: {id: number};
  constructor(private route: ActivatedRoute) { }
  ngOnInit() {
    this.user = {
      id: this.route.snapshot.params['id']
    }
    // Update when route parameter change
    this.route.params.subscribe(
      (params: Params) => {
        this.user.id = params['id'];
      }
    );
  }
}
```


## Preserve Query Parameters from parent component
> user.component.ts
```typeScript
onEdit() {
  this.router.navigate(['edit', {relativeTo: this.route, queryParamsHandling: 'preserve'}])
}
```

## Child Routes
> app.module.ts
```typeScript
const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  // { path: 'users', component: UsersComponent },
  // { path: 'users/:id', component: UserComponent }
  { path: 'users', component: UsersComponent, children: [
    { path: ':id', component: UserComponent }
  ]},
]
```
> users.component.ts
```html
<!-- <app-user></app-user> -->
<router-outlet></router-outlet>
```


## Move Routing to routing file configuration
> app-routing.module.ts
```typeScript
const appRoutes: Routes = [...]
@NgModule({
  imports: [RouterModule.forRoot(appRoutes)],
  exports: [RouterModule]
})
```
> app.module.ts
```typeScript
imports: [AppRoutingModule]
```


## Guards
Guards protects routes from users fthat they’re not allowed to access to certain areas. 
### Guard Types
* **CanActivate**: Decides if a route can be activated
* **CanActivateChild**: Decides if children routes of a route can be activated
* **CanDeactivate**: Decides if a route can be deactivated
> auth.guard.ts
```typeScript
export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean;
}

@Injectable()
export class AuthGuard implements CanActivate, CanActivateChild, CanDeactivate<CanComponentDeactivate> {
  constructor(private authService: AuthService) {}

  canActivate( next: ActivatedRouteSnapshot,
               state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.authService.isAuthenticated();
  }

  canActivateChild( next: ActivatedRouteSnapshot,
                    state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.canActivate(next, state);
  }

  canDeactivate( component: CanComponentDeactivate,
                 next: ActivatedRouteSnapshot,
                 state: RouterStateSnapshot,
                 nextState?: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return component.canDeactivate();
  }
}
```
> app-routing.module.ts
```typeScript
{ path: 'users', canActivate: [AuthGuard], component: UsersComponent, children: [
  { path: ':id/:name', component: UserComponent },
]},
{ path: 'servers', canActivateChild: [AuthGuard], component: ServersComponent, children: [
  { path: ':id', component: ServerComponent },
  { path: ':id/edit', component: EditServerComponent, canDeactivate: [AuthGuard] },
]},
```
> app.module.ts
```typeScript
providers: [AuthGuard]
```
> edit-server.component.ts
```typeScript
export class EditServerComponent implements CanDeactivateComponent {
  canDeactivate(): Observable<boolean> | Promise<boolean> | boolean {
    if (this.serverName !== this.server.name) {
      return confirm('Do you want to discard the changes?');
    } else {
      return true;
    }
  }
}
```


## Interceptors
Intercepts and handles an HttpRequest or HttpResponse. They make that every HTTP request have a middleware attach.

> auth.interceptor.ts
```typeScript
@Injectable()
class AuthInterceptor implements HttpInterceptor {

  constructor( private authService: AuthService ) { }

  intercept( request: HttpRequest<unknown>, next: HttpHandler ): Observable<HttpEvent<unknown>> {
    const authToken: string = this.authService.getToken();
    const authRequest: HttpRequest<unknown> = request.clone( {
      headers: request.headers.set( 'Authorization', 'Bearer ' + authToken ) // 'Bearer ' + authToken it's just a convention
      // Same header as req.headers.authorization of check-auth (case unsensitive)
      // .set methods adds a new header or override it if already exist
    } );
    return next.handle( authRequest );
  }
}

export const AuthInterceptorProvider = {
  provide: HTTP_INTERCEPTORS,
  useClass: AuthInterceptor,
  multi: true
}; // multi as true adds a new Interceptor instead to override the existing ones
```
> error.interceptor.ts
```typeScript
@Injectable()
class ErrorInterceptor implements HttpInterceptor {

  constructor( private snackBarService: SnackBarService ) { }

  intercept( request: HttpRequest<unknown>, next: HttpHandler ): Observable<HttpEvent<unknown>> {
    return next.handle( request ).pipe(
      catchError( ( error: HttpErrorResponse ) => {
        this.snackBarService.open( error.error.message, null, {
          duration: 3000,
          panelClass: [ 'alert', 'alert-danger', 'shadow-sm' ]
        } );
        return throwError( error );
      } ) // .catchError operator is provided by Rxjs to handle errors
    );
  }
}

export const ErrorInterceptorProvider = {
  provide: HTTP_INTERCEPTORS,
  useClass: ErrorInterceptor,
  multi: true
}; // multi as true adds a new Interceptor instead to override the existing ones
```

## Passing data to a Route
### Static data
> app-routing.module.ts
```typeScript
{ path: 'not-found', component: ErrorPageComponent, data: {message: '404 - Page not found!'} },
{ path: '**', redirectTo: '/not-found' }
```
> error-message.component.ts
```typeScript
constructor(private route: ActivatedRoute) { }
ngOnInit() {
  this.errorMessage = this.route.snapshot.data['message'];
}
```

### Dynamic data to a Route with Resolve Guard 
Run code before page render
> server-resolver.guard.ts
```typeScript
export class ServerResolverGuard implements Resolve<Server> {
  resolve(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<Server> | Promise<Server> | Server {
    return this.serversService.getServer(+route.params['id']);
  }
}
```
> app-routing.module.ts
```typeScript
{ path: 'servers/:id', component: ServerComponent, resolve: {serverResolver: ServerResolverGuard} }
```
> server.component.ts
```typeScript
ngOnInit() {
  /* Remove Fetching Route Query Parameters from url */

  this.route.data.subscribe(
    (data: Data) => {
      this.server = data['serverResolver'];
    }
  );
}
```


## Compatibility with old browsers in real aplication
> app-routing.module.ts
```typeScript
imports: [RouterModule.forRoot(appRoutes, {useHash: true})],
```


# Observables

## Subjects
To untelated components comunication, we use Observables throw services intead Event Emitters.
We need to unsubscribre suscriptions to avoid memory leak. Observables connected to features build into Angular, like httpClient, don't need to store and unsubscribe subscriptions. 
### _Examples_
* **_Example 1_**
> shopping-list.service.ts
```typeScript
startedEditing = new Subject<number>();
getIngredient(index: number) {
  return this.ingredients[index];
}
```
> shopping-list.component.ts
```typeScript
onEditItem(index: number) {
  this.shoppingListService.startedEditing.next(index);
}
```
> shopping-edit.component.ts
```typeScript
ngOnInit() {
  this.shoppingListService.startedEditing.subscribe(
    (index: number) => {
      this.editedItem = this.shoppingListService.getIngredient(index);
    }
  );
}
```

* **_Example 2_**
> ingridients.service.ts
```typeScript
ingredientsChanged = new Subject<Ingredient[]>();
addIngredients(ingredient: Ingredient) {
  this.ingredients.push(ingredient); // Don't update view because is a copy, so we have to inform that array changed
  this.ingredientsChanged.next(this.ingredients.slice()); // Emit ingredients when add a new one
}
```
> ingridients.component.ts
```typeScript
private subscription: Subscription;
constructor(private ingridientsService: IngridientsService) {}
ngOnInit() {
  this.ingredients = this.ingridientsService.getIngredients(); // Get Ingridients for the first time
  this.subscription = this.ingridientsService.ingredientsChanged.subscribe(
    (ingredients: Ingredient[]) => {
      this.ingredients = ingredients; // Get Ingridients when Ingredients Change
    }
  );
}
ngOnDestroy() {
  this.subscription.unsubscribe();
}
```

* **_Example 3_**
> recipe.service.ts
```typeScript
export class RecipeService {
  recipesChanged = new Subject<Recipe[]>(); 
  addRecipe(recipe: Recipe) {
    this.recipes.push(recipe);
    this.recipesChanged.next(this.recipes.slice()); // Emit recipes when add a new one
  }

  updateRecipe(index: number, newRecipe: Recipe) {
    this.recipes[index] = newRecipe;
    this.recipesChanged.next(this.recipes.slice()); // Emit recipes when add a new one
  }
}
```

> recipe-list.component.ts
```typeScript
subscription: Subscription;
ngOnInit() {
  this.recipes = this.recipeService.getRecipes(); // Get Ingridients for the first time
  this.subscription = this.recipeService.recipesChanged.subscribe(
    (recipes: Recipe[]) => {
      this.recipes = recipes; // Get Ingridients when Ingredients Change
    }
  );
}
ngOnDestroy() {
  this.subscription.unsubscribe();
}
```

* **_Example 4_**
> error.service.ts
```typeScript
export class ErrorService {
    private onErrorChanges: ReplaySubject<number> = new ReplaySubject( 1 );

    getErrorChangeObservable(): Observable<number> {
        return this.onErrorChanges.asObservable();
    }

    updateError( errorType: number ): void {
        this.onErrorChanges.next( errorType );
    }
}
```

> layer.service.ts
```typeScript
@Injectable()
export class LayerService {
	constructor( private errorService: ErrorService ) { }

	notFound() {
		this.errorService.updateError( 404 );
	}
}
```

> home.component.ts
```typeScript
export class HomeComponent implements OnInit {
	errorType: number;
	constructor( private errorService: ErrorService ) { }

	ngOnInit(): void {
	    this.errorService.getErrorChangeObservable().subscribe( ( errorType: number ) => {
	        this.errorType = errorType;
	    } );
	}
}
```


# Forms      
## Template-Driving Forms 
Angular infers the form from the DOM (ngForms). FormModule must be imported on the component's module.

### _Examples_
* **_Example 1_**
> app.component.html
```html
<form (ngSubmit)="onSubmit()" #formRef="ngForm"></form>
```
> app.component.ts
```typeScript
@ViewChild('formRef') signupForm: NgForm;
onSubmit() {
  console.log(this.signupForm.value);
}
```
* **_Example 2_**
> app.component.html
```html
<form (ngSubmit)="onSubmit(formRef)" #formRef="ngForm">
  <button type="submit">Submit</button>
</form>
```
> app.component.ts
```typeScript
onSubmit(signupForm: NgForm) {
  console.log(signupForm.value);
}
```


### Form validation
> app.component.html
```html
<input type="email" id="email" class="form-control"
       name="email"
       ngModel
       required
       email
       #email="ngModel"
>
<span class="help-block" *ngIf="!email.valid && email.touched">Please enter a valid value!</span>
<button class="btn btn-primary" type="submit" [disabled]="!formRef.valid">Submit</button>
```
> app.component.css
```typeScript
input.ng-invalid.ng-touched {
  border-color: red;
}
```

### Property Binding with NgModel
> app.component.html
```html
<select id="secret" class="form-control"
        name="secret"
        [ngModel]="defaultQuestion"
>
  <option value="pet">Your first Pet?</option>
  <option value="teacher">Your first teacher?</option>
</select>
```
> app.component.ts
```typeScript
defaultQuestion = 'teacher';
```

### Two-way-binding with NgModel
> app.component.html
```html
<textarea rows="3" class="form-control"
          name="questionAnswer"
          [(ngModel)]="answer"
></textarea>
<p>Your reply: {{answer}}</p>
```
> app.component.ts
```typeScript
answer = '';
```

### Form Group & Form Controls
> app.component.html
```html
<div id="user-data"
     ngModelGroup="userData"
     #userData="ngModelGroup"
>
</div>
<p *ngIf="!userData.valid && userData.touched">User Data is invalid!</p>
```

### Radio Buttons
> app.component.html
```html
<div class="radio" *ngFor="let gender of genders">
  <label>
    <input type="radio"
           name="gender"
           ngModel
           [value]="gender"
           required
    >
     {{gender}}
  </label>
</div>
```
> app.component.ts
```typeScript
genders = ['male', 'female'];
```

### Reset form
> app.component.ts
```typeScript
user = { ... }
onSubmit(signupForm: NgForm) {
  this.user.username = this.signupForm.value.userData.username;
  ...
  this.signupForm.resetForm(); // resets the form and its submitted status
}
```


## Reactive Forms
Form is created propgrammatically and synchronized with the DOM.
### _Example_
> app.module.ts
```typeScript
imports: [ ReactiveFormsModule ]
```
> app.component.ts
```typeScript
export class AppComponent implements OnInit {
  signupForm: FormGroup;
  
  ngOnInit () {
    this.signupForm = new FormGroup({
      'username': new FormControl(null),
      'email': new FormControl(null),
      'gender': new FormControl('male')
    });
  }
}
onSubmit() {
  console.log(this.signupForm.value);
}
```
> app.component.html
```html
<form [formGroup]="signupForm" (ngSubmit)="onSubmit()">
  <input type="text" id="username" class="form-control" formControlName="username">
  ...
</form>
```

### Forms Validation
> app.component.ts
```typeScript
ngOnInit () {
  this.signupForm = new FormGroup({
    'username': new FormControl(null, Validators.required),
    'email': new FormControl(null, [Validators.required, Validators.email]),
    'gender': new FormControl('male')
  });
}
```
> app.component.html
```html
</form>
  <div class="form-group">
    <input type="text" id="username" class="form-control" formControlName="username">
    <span class="help-block" *ngIf="!signupForm.get('username').valid && signupForm.get('username').touched">Please, enter a valid username!</span>
  </div>
  <span class="help-block" *ngIf="!signupForm.valid && signupForm.touched">Please, enter a valid email!</span>
</form>
```

### Form Group
> app.component.ts
```typeScript
ngOnInit () {
  this.signupForm = new FormGroup({
    'userData': new FormGroup({
      'username': new FormControl(null, Validators.required),
      'email': new FormControl(null, [Validators.required, Validators.email]),
    }),
    ...
  });
}
```
> app.component.html
```html
<div formGroupName="userData">
  <input type="text" id="username" class="form-control" formControlName="username">
  <span class="help-block" *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched">Please, enter a valid username!</span>
</div>
```

### Form Array
> app.component.ts
```typeScript
hobbies: FormArray;
ngOnInit () {
  this.signupForm = new FormGroup({
    'hobbies': new FormArray([])
  });
  this.hobbies = <FormArray>this.signupForm.get('hobbies');
}
onAddHobby() {
  const control = new FormControl(null, Validators.required);
  this.hobbies.push(control);
}
```
> app.component.html
```html
<div class="form-group" formArrayName="hobbies">
  <button type="button" class="btn btn-success btn-sm" (click)="onAddHobby()">+ Hobby</button>
  <div class="form-group" *ngFor="let hobbyContol of hobbies.controls; let i = index">
    <input type="text" class="form-control" [formControlName]="i">
  </div>
</div>
```

### Custom Validators
> app.component.ts
```typeScript
forbiddenUsernames = ['Chris', 'Anna'];
ngOnInit () {
  this.signupForm = new FormGroup({
    'userData': new FormGroup({
      'username': new FormControl(null, [Validators.required, this.forbiddenNames.bind(this)]),
    }),
  });
}
forbiddenNames(control: FormControl): {[s: string]: boolean} {
  if (this.forbiddenUsernames.indexOf(control.value) !== -1) {
    return {'nameIsForbbiden': true};
  }
  return null; // never return return {'nameIsForbbiden': false}
}
```
> app.component.html
```html
<input type="text" id="username" class="form-control" formControlName="username">
<span class="help-block" *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched">
  <span *ngIf="signupForm.get('userData.username').errors['nameIsForbidden']">This name is invalid!</span>
  <span *ngIf="signupForm.get('userData.username').errors['required']">This fiel is required!</span>
</span>
```

### Custom Async Validators
> app.component.ts
```typeScript
ngOnInit () {
  this.signupForm = new FormGroup({
    'userData': new FormGroup({
      'email': new FormControl(null, [Validators.required, Validators.email], this.forbiddenEmails),
    }),
  });
}
forbiddenEmails(control: FormControl): Promise<any> | Observable<any> {
  const promise = new Promise<any>((resolve, reject) => {
    setTimeout(() => {
      if(control.value === 'test@test.com') {
        resolve({'emailIsForbidden': true});
      } else {
        resolve(null);
      }
    }, 1500);
  });
  return promise;
}
```

### Reacting to Status or Value Changes
```typeScript
ngOnInit () {
  this.signupForm.valueChanges.subscribe(
    (value) => console.log(value)
  );
  this.signupForm.statusChanges.subscribe(
    (status) => console.log(status)
  );
}

updateImage() {
  this.signupForm.get('name').updateValueAndValidity(); // force update and validate
}
```


## Setting and Patching Values
For Template-Driving and Reactive Forms, sets hardcore values.
### Setting all form
```typeScript
this.signupForm.setValue({
  'userData': {
    'username': 'Max',
    'email': 'max@test.com',
  },
  'gender': 'male',
  'hobbies': []
});
```
### Patching some data of the form
```typeScript
this.signupForm.patchValue({
  'userData': {
    'username': 'Anna',
  },
});
```
### Reset form
```typeScript
onSubmit() {
  this.signupForm.reset();
}
```


# Pipes
Transform data. When multiple pipes are used, the order is important, because each pipe will tranform the result of the previous pipe.
> app.component.html
```html
{{ today | date: 'fullDate' | uppercase }}
```


## Custom Pipes
> shorten.pipe.ts
```typeScript
@Pipe({
  name: 'shorten',
  pure: false // Update whenever data changes
});

export class ShortenPipe implements PipeTransform {
  transform(value: any, limit: number): any {
    if (value.length > limit) {
      return value.substring(0, limit) + '...';
    } else {
      return value;
    }
  }
}
```
> app.component.html
```html
{{ server.name | shorten:15 }}
```

### Async Pipe
> app.component.ts
```typeScript
appStatus = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve('stable');
  }, 2000);
});
```
> app.component.html
```html
<h2>App Status: {{ appStatus | async }}</h2>
```



# HTTP
> app.module.ts
```typeScript
imports: [ HttpClientModule ],
```
> server.service.ts
```typeScript
export class ServerService {
  constructor( private http: HttpClient ) {
  }
  postServers( servers: Server[] ) {
    // return this.http.post('https://sumbul-ng-http.firebaseio.com/data.json', servers); // Append
    return this.http.put( 'https://sumbul-ng-http.firebaseio.com/data.json', servers ); // Overwrite existing data
  }
  getServers() {
    return this.http.get( 'https://sumbul-ng-http.firebaseio.com/data.json' )
               .map(
                 ( servers: Server[] ) => {
                   for ( const server of servers ) {
                     server.name = 'FETCHED_' + server.name;
                   }
                   return servers;
                 }
               )
               .catch(
                 ( error: HttpErrorResponse ) => {
                   return Observable.throw( error );
                 }
               );
  }
  getAppName() {
    return this.http.get( 'https://sumbul-ng-http.firebaseio.com/appName.json' );
  }
}
```
> app.component.ts
```typeScript
servers: Server[];
appName = this.serverService.getAppName();
constructor(private serverService: ServerService) {}
onAddServer( name: string ) {
  this.servers.push( new Server(name, capacity, id) );
}
onPost() {
  this.httpService.postServers( this.servers ).subscribe(
    ( response ) => console.log( response ),
    ( error ) => console.log( error )
  );
}

onGet() {
  this.httpService.getServers().subscribe(
    ( servers: Server[] ) => this.servers = servers,
    ( error ) => console.log( error )
  );
}
```


## User Authentication
Setting up the **Firebase SDK** for signUp and signIn users.
Terminal command: `npm install --save firebase`.
> auth.service.ts
```typeScript
import * as firebase from 'firebase';
export class AuthService {
  signupUser(email: string, password: string) {
    firebase.auth().createUserWithEmailAndPassword(email, password)
      .catch(
        error => console.log(error)
      );
  }
  signinUser(email: string, password: string) {
    firebase.auth().signInWithEmailAndPassword(email, password)
      .then(
        response => console.log(response)
      )
      .catch(
        error => console.log(error)
      );
  }
}
```
> app.component.ts 
```typeScript
import * as firebase from 'firebase';
ngOnInit() {
  firebase.initializeApp({
    apiKey: "AIzaSyDVDQ5s2WagIbb8UMVHiJXk6xbe77KUJJQ",
    authDomain: "sumbul-ng-recipebook.firebaseapp.com"
  });
}
```
> signup.component.ts 
```typeScript
constructor(private authService: AuthService) { }
onSignup(form: NgForm) {
  const email = form.value.email;
  const password = form.value.password;
  this.authService.signupUser(email, password);
}
```
> signin.component.ts 
```typeScript
constructor(private authService: AuthService) { }
onSignin(form: NgForm) {
  const email = form.value.email;
  const password = form.value.password;
  this.authService.signinUser(email, password);
}
```

### Sending the Tocken authentication
> auth.service.ts 
```typeScript
token: string;
getToken() {
  return this.token;
}
signinUser(email: string, password: string) {
  firebase.auth().signInWithEmailAndPassword( email, password )
    .then(
      response => {
        firebase.auth().currentUser.getToken()
          .then(
            (token: string) => this.token = token
          );
      }
    )
    .catch(
      error => console.log( error )
    );
}
signupUser( email: string, password: string ) {
  firebase.auth().createUserWithEmailAndPassword( email, password )
    .catch(
      error => console.log( error )
    );
}
logout() {
  firebase.auth().signOut();
  this.token = null;
}
isAuthenticated() {
  return this.token != null;
}
```
> server.service.ts
```typeScript
postServers(servers: Server[]) {
  const token = this.authService.getToken();
  // return this.http.post('https://sumbul-ng-http.firebaseio.com/data.json?auth=' + token, servers); // Append
  return this.http.put( 'https://sumbul-ng-http.firebaseio.com/data.json?auth=' + token, servers ); // Overwrite existing data
}
getServers() {
  const token = this.authService.getToken();
  return this.http.get( 'https://sumbul-ng-recipebook.firebaseio.com/data.json?auth=' + token, servers );
}
```

### Checking and using authentication status
> auth.service.ts
```typeScript
isAuthenticated() {
  return this.token != null;
}
```
> header.component.html
```html
<ng-template [ngIf]="!authService.isAuthenticated()">
  <li><a routerLink="/signup">Register</a></li>
  <li><a routerLink="/signin">Login</a></li>
</ng-template>
```

### Logout
> auth.service.ts
```typeScript
logout() {
  firebase.auth().signOut();
  this.token = null;
}
```
> header.component.html
```html
<ng-template [ngIf]="authService.isAuthenticated()">
  <li><a (click)="authService.logout()">Logout</a></li>
</ng-template>
```

### Route protection 
> auth.guard.ts
```typeScript
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService) {}
  canActivate(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.authService.isAuthenticated();
  }
}
```
> app-routing.module.ts
```typeScript
{ path: 'new', component: ServerEditComponent, canActivate: [AuthGuard]}, 
{ path: ':id/edit', component: ServerEditComponent, canActivate: [AuthGuard]},
```


# Feature Module
It make the code more mantenaible and optimizable, loading only the imports you need on this module.
> servers.module.ts
```typeScript
@NgModule({
  declarations: [ ServersComponent, ServerEditComponent ],
  imports: [
    CommonModule,
    FormsModule,
    ServersRoutingModule,
  ],
  providers: [ ServersService, HttpService, AuthService ],
  exports: [ ServersComponent ] // makes ServersComponent accessible to AppModule
})
```
> app.module.ts
```typeScript
@NgModule({
  ...
  imports: [
    ...
    ServersModule,
  ]
})
```


## Routing on Feature Modules
`http://localhost:4200/servers/(edit:2962)`

> servers-routing.module.ts
```typeScript
const routes: Routes = [ {
    path: 'servers', canActivateChild: [ AuthGuard ], children: [
    {path: ':id', component: EditServerComponent, outlet: 'edit'},
  ] },
];

@NgModule( {
  imports: [ RouterModule.forChild( routes ) ],
  exports: [ RouterModule ],
  providers: [ AuthGuard ]
} )

export class ServersRoutingModule {}
```
> servers.module.ts
```typeScript
@NgModule({
  ...
  imports: [
    ...
    ServersRoutingModule,
  ]
})
```
> servers.component.html
```html
<router-outlet name="edit"></router-outlet>
```



# Animations
Animation consist in switching between **state**s with **transition**s.
> app.component.ts
```typeScript
@Component({
  ...
  animations: [
    trigger('divState', [
      state('normal', style({
        'background-color': 'red',
        'transform': 'translateX(0)'
      })),
      state('highlighted', style({
        'background-color': 'blue',
        'transform': 'translateX(100px)'
      })),
      transition('normal => highlighted', animate(300)),
      transition('highlighted => normal', animate(800))
    ])
  ]
})
export class AppComponent {
  state = 'normal';
  onAnimate() {
    this.state === 'normal' ? this.state = 'highlighted' : this.state = 'normal';
  }
}
```
> app.component.html
```html
<div [@divState]="state" (click)="onAnimate()"></div>
```


## Advanced Transitions
```typeScript
state('shrunken', style({
  'background-color': 'green',
  'transform': 'translateX(0) scale(0.5)'
})),
transition('shrunken <=> *', [
  // Define multiple steps on a transition
  style({ // With style without animate, the style is instantly applied
    'background-color': 'orange',
    'border-radius': '0px'
  }),
  animate(2000, style({ // With animate and style, the style is applied over some time
    'border-radius': '50%'
  })),
  animate(500) // With animate without style, transition to the end state
])
```


## Enter and Leave Transitions
The **void** state refers at the State of an element before is added or after is removed to/from the DOM.
* **Enter Transition**: `void => *` or `:enter`.
* **Leave Transition**: `* => void` or `:leave`.
```typeScript
trigger('list1', [
  state('in', style({
    opacity: 1,
    transform: 'translateX(0)'
  })),
  transition('void => *', [ // Elements that wasn't added to the DOM at the beginning
    style({
      opacity: 0,
      transform: 'translateX(-100px)'
    }),
    animate(300)
  ]),
  transition('* => void', [ // Elements that are removed from the DOM
    animate(300, style({
      opacity: 0,
      transform: 'translateX(100px)'
    }))
  ]),
]),
```

### Block Initial Render animation
When an elemet have an **Enter Transition**, also is applied at the fist render of the aplication. To avoid that, or apply another Style, can be applied another **Enter Transition** to parent DOM elemet.
> app.component.ts
```typeScript
trigger('blockInitialRenderAnimation', [
  transition('* => void', [])
])
```
> app.component.html
```html
<ul class="list-group" [@blockInitialRenderAnimation]>
  <li class="list-group-item" [@list1] *ngFor="let item of list">
    {{ item }}
  </li>
</ul>
```

## Keyframes
By default during a Transition, all Steps of an Animation last the same duration. **Keyframes** are used to set a specific duration to each step, defining the **Offset** parameter.
```typeScript
transition('void => *', [
  animate(1000, keyframes([
    style({
      opacity: 0,
      transform: 'translateX(-100px)',
      offset: 0
    }),
    style({
      opacity: 0.5,
      transform: 'translateX(-50px)',
      offset: 0.3
    }),
    style({
      opacity: 1,
      transform: 'translateX(-20px)',
      offset: 0.8
    }),
    style({
      opacity: 1,
      transform: 'translateX(0px)',
      offset: 1
    }),
  ]))
]),
```

## Grouping Transitions
To **Group** Animation that will be perfomed at the same time.
```typeScript
transition('* => void', [
  group([
    animate(800, style({
      opacity: 0,
      transform: 'translateX(100px)'
    })),
    animate(300, style({
      color: 'red'
    }))
  ])
])
```


## Animation Callbacks
Listen **start** or **done** animation events  a trigger.
```html
<div class="animated-div" 
  [@divState]="state" 
  (@divState.start)="animationStarted($event)"
  (@divState.done)="animationEnded($event)"
></div>
```


# Unit Testing
* **describe**: Unit test description.
* **beforeEach**: code executed **before each** test.
* **it**: Each block beginning with **it** is a test, execuded totaly independent of the blocks before it.
> app.component.spec.ts
```typeScript
import { TestBed, async } from '@angular/core/testing';
import { AppComponent } from './app.component';

describe('App: CompleteGuideFinalWebpack', () => {
  let component: AppComponent;
  let fixture: ComponentFixture<AppComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({ // Configure the module for our testing
      declarations: [ // Declaration of which components we want to have in this testing environment
        AppComponent
      ],
    }); // .compileComponents() There's not needed when we're using webpack setup (Angular CLI)
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(AppComponent); // Create a component
    component = fixture.componentInstance; // Get the instance of the component created
    fixture.detectChanges();
  });

  it('should create the app', async(() => {
    expect(component).toBeTruthy(); // Get and compare the expected result
  }));

  it(`should have as title 'app works!'`, async(() => {
    expect(component.title).toEqual('app works!');
  }));

  it('should render title in a h1 tag', async(() => {
    let compiled: HTMLElement = fixture.nativeElement; // Get the compiled component
    expect(compiled.querySelector('h1').textContent).toContain('app works!');
  }));
});
```


## Service Dependencies
To get acces to a service it's necessary to inject it into the component in the testing eviroment.
> user.service.ts
```typeScript
export class UserService {
  user = {
    name: 'Max'
  };
}
```
> user.component.spec.ts
```typeScript
import { UserService } from "./user.service";
describe('Component: User', () => {
  ...
  it('should use the user name from the service', () => {
    let userService = fixture.debugElement.injector.get(UserService); // Inject the service and get the intance of it
    fixture.detectChanges(); // To update the properties
    expect(userService.user.name).toEqual(app.user.name);
  });
}
```

## Simulating Async Tasks
> data.service.ts
```typeScript
export class DataService {
  getDetails() {
    const resultPromise = new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve('Data');
      }, 1500);
    });
    return resultPromise;
  }
}
```
> user.component.spec.ts
```typeScript
import { async } from '@angular/core/testing';
...
it('should fetch data successfully if called asynchronously', async(() => { // Async function
  let fixture = TestBed.createComponent(UserComponent);
  let app = fixture.debugElement.componentInstance;
  let dataService = fixture.debugElement.injector.get(DataService);
  let spy = spyOn(dataService, 'getDetails')
    .and.returnValue(Promise.resolve('Data')); // Spy the service's method and save the returned value
  fixture.detectChanges();
  fixture.whenStable().then(() => {  // Wait until async task are finished
    expect(app.data).toBe('Data');
  });
}));  
```

### Fake Async Tasks
> user.component.spec.ts
```typeScript
it('should fetch data successfully if called asynchronously', fakeAsync(() => { // Fake Async function
  let fixture = TestBed.createComponent(UserComponent);
  let app = fixture.debugElement.componentInstance;
  let dataService = fixture.debugElement.injector.get(DataService);
  let spy = spyOn(dataService, 'getDetails')
    .and.returnValue(Promise.resolve('Data'));
  fixture.detectChanges();
  tick(); // Finish immediately all async tasks, only in Fake Async environments
  expect(app.data).toBe('Data');
}));
```


## Isolated Tests 
> reverse.pipe.ts
```typeScript
import { Pipe } from "@angular/core";
@Pipe({
  name: 'reverse'
})
export class ReversePipe {
  transform(value: string) {
    return value.split("").reverse().join("");
  }
}
```
> reverse.pipe.spec.ts
```typeScript
import { ReversePipe } from "./reverse.pipe";
describe('Pipe: ReversePipe', () => {
  it('should reverse the inputs', () => {
    let reversePipe = new ReversePipe(); // Isolated: doesn't depend on any other piece of the application.
    expect(reversePipe.transform('hello')).toEqual('olleh');
  });
});
```



# Angular 6
The breaking change of Angular 6 is related with RxJS library, that it is used for Observables.
**rxjs-compat** package can be installed to main the old code working with the new RxJS 6 version.
Imports and operator usage have changed.

## Updates
> Angular 2
```typeScript
import { Observable } from "rxjs/Observable";
import 'rxjs/Rx'; // This imports everithing or...
// all the bellow imports
import "rxjs/add/observable/of";
import "rxjs/add/observable/throw";
import "rxjs/add/operator/map";
import "rxjs/add/operator/mergeMap";
...
.map(data => {
  return data.map(el => ({ title: el.title, body: el.body }));
})
.catch(error => {
  return Observable.throw('Semething went wrong!');
})
```
> Angular 6
```typeScript
import { Observable, of, throwError } from "rxjs";
import { map, catchError } "rxjs/operators"; // catch it's renamed to catchError
...
.pipe(map(data => {
  return data.map(el => ({ title: el.title, body: el.body }));
}), catchError(error => {
  return throwError('Semething went wrong!');
}));
```

## Deprecations and Removals
> Angular 2 
```html
<template>
```
```typeScript
@angular/http
```
> Angular 6
```html
<ng-template>
```
```typeScript
@angular/common/http
```

## New approaches
Inject services to app.module, and be accesible to all project.
It is the same than add the service on the app.module's provider, and still working.
```typeScript
@Injectable({providedIn: 'root'})
``` 

## Angular Elements
Allows to dynamically insert HTML code holding Angular Components AFTER the angular App has been compiled & loaded.

### Packages:
> package.json
* @angular/elements
* @webcomponents/webcomponentsjs

> angular.json
"scripts": [
  "node_modules/@webcomponents/webcomponentsjs/custom-elements-es5-adapter.js"
]

### _Example_
> alert.component.ts
```typeScript
@Component({
  selecor: 'app-alert',
  template: '<div>This is an alert {{ message }}</div>',
  ...
})
export class AlertComponent {
  @Input() message: string;
}
```
> app.component.ts
```typeScript
@Component({
  selecor: 'app-root',
  template: '<div [innerHTML]="content"></div>',
  ...
})
export class AppComponent {
  content = null;

  constructor(injector: Injector, domSanitizer: DomSanitizer) {
    const alertElement = createCustomElement(AlertComponent, {injector});
    customElements.define('my-alert', alertElement);
    setTimeout(() => {
      this.content = domSanitizer.bypassSecurityTrustHtml('<my-alert message="Rendered dynamicaly"></my-alert>');
    }, 1000);
  }
}
```
> app.module.ts 
```typeScript
@NgModule( {
  ...
  entryComponents: [AlertComponent]
} );
```
> DOM
```html
<app-root>
  <app-alert>
    <my-alert>
      <div>This is an alert Rendered dynamicaly</div>
    </my-alert>
  </app-alert>
</app-root>
```

# Typescript 6
## Types
```typeScript
let myString: string;
myString = 'This is a string';

let anotherString = 'This is a string without explicit typing';

let yetAnotherString; // By default type 'any'
yetAnotherString = 'This is a string without explicit typing';
yetAnotherString = 5;

// Other basics types
let aString: string;
let aNumber: number;
let aBoolean: boolean;
let anArray: Array<any>; // It's a Generics type: types which can hold several types.
let anything: any; // It's a Generics type: types which can hold several types.
```

Arrays and Objects are reference values and not primitive values. That means when we return them, we are returning a reference. If we update them, we are updating the original element. To avoid that, we can do a copy using `[ …array ]` or `array.slice()` for Arrays and `{...object}` or `Object.assign( {}, object )` for Objects.


## Classes
```typeScript
class Car {
  engineName: string;
  gears: number;
  private speed: number; // Private: olny accesible from inside the class

  constructor(speed: number) {
      this.speed = speed || 0;
  }
  accelerate(): void { this.speed++; }
  throttle():void { this.speed--; }
  getSpeed():void { console.log(this.speed); }
  static numberOfWheels(): number { return 4; } // Static: callable without intanticiate it in a new object.
}
let car = new Car(5);
car.accelerate();
car.getSpeed();
console.log(Car.numberOfWheels()); // Using the Car class becouse it's a static function
```

## Interface
Whatever implements an interface, needs to implement all the properties defined.
Iterfaces allows create secure object implementation, without create a class.
Interfaces can also contain functions.
```typeScript
interface User {
    username: string;
    password: string;
    confirmPassword?: string; // Optional property => Does not have to be implemented
}
let user: User;
user = {username: 'max', password: 'supersecret'};

interface CanDrive {
    accelerate(speed:number): void;
}
let car: CanDrive = {
    accelerate: function (speed:number) {
        // ...
    }
};
```

## Modules
TypeScript is modular, we can divide our code up over several files
In Angular 2 we then use  "import {} from ''" to access the code in these files
We export a class, interface, variable, ... by adding 'export' keyword in front of it
```typeScript
export class ExportedClass { ... }
```



# External Links
* ECMAScript 6 (ES6): [https://carlosazaustre.es/ecmascript-6-el-nuevo-estandar-de-javascript/](https://carlosazaustre.es/ecmascript-6-el-nuevo-estandar-de-javascript/)
* ES6 vs TypeScript: [http://blog.enriqueoriol.com/2016/06/angular2-aprendo-es6-o-typescript.html](http://blog.enriqueoriol.com/2016/06/angular2-aprendo-es6-o-typescript.html)