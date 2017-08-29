
> TODO 
> 
> * Abstract the document out for Higher Ed rather than ASU
> * Expand 3rd layer explanation with examples. Use React? 
> * Split method. Define philosophy of approach, and then define the method
> * Build out mini UI kit example on Github pages
> * Write out Bower idea
> * Separate ASU Implementation from Higher Ed, including immediate benefits and goals
> * Explain which layer color-palette definitions will be defined in and why. (First Layer)
 
 
# Synopsis

Arizona State University is a huge academic institution with hundreds of sub-organizations and departments. Each of the smaller entities have various use cases requiring the deployment of websites or applications in order to assist them in their completion of the University mission.

Left unchecked, exponential growth on the internet can lead to currrent and prospective students having a fragmented perception of the University.

We want to improve the public perception of our institution by providing a unified experience across all online applications and websites.

In this document I will attempt to lay out a method for writing CSS rules, as well as an efficient process for deploying defined web standards across a large organization that uses a variety of platforms for as many use cases.

## Current State

The Web Standards Committee is responsible for defining a set of styling standards that all sub-organizations need to implement on their sites/apps. This is necessary for unifying the institutions brand across all of its channels, but the process of deploying mandated changes can be slow moving and difficult to implement.

Standards are decided upon but (unless they use Webspark) the implementation by other groups is site or app specific which means that there is serious duplication of work going on throughout the University. Larger organizations may not see this as a problem, however the cost of development and implementation by smaller orgs can be serious.

Even for ASU's central development group new standards can be difficult to roll out and even more so for the University brandguide.

How many thousands of hours are wasted in chasing the proper implementation of web standards across the University?

We want to build an efficient, healthy environment for employees & students across the university to reference a centralized, accessible, extensible, and understandable resource for Web Standards.

Done properly, we can create a fun and efficient environment for developers to consume and contribute to the University's image. We can account for a majority of the requirements that the sub-organizations and departments have on their platforms, and we can build a development ecosystem that allows for easy optimization of the Web Standards to improve the student experience.


# How to Web Standardize?

Let's unpack that question.

__How do you write standards so that they can be consumed across a variety of platforms and applications?__ Large organizations need to understand that different deployments may implement various HTML components differently, and that each case may have its own theming implemented for elements that may not be accounted for in the standards. The rules should be designed in a fashion that allows a variety of developers to implement a single base library with relatively little impact one custom elements other than the implementation of Web Standards. 

__Possible Solution__: Self-contained component-based rules, with a wrapper class that allows implementers to fragment the standards theme so that it doesn't conflict with custom items in their application that may fall out of the defined standards.

Other than existing in a semantically correct HTML page, components shouldn't make any assumptions about the placement of elements around them. This means no margins on the root of a component!.

Designing with that in mind should allow developers to write reusable rules for elements to be placed anywhere by anyone who would like to use them.

__How do you distribute the standards across a large academic institution? How do you do it quickly?__ The solution will need to be centralized and easily available to the public. A change to the standards should quickly roll out and be available for use by other development groups.

__Possible Solution__: A centrally located & version-controlled repository, linked to a CDN that refreshes when changes are made. A central source for mandated styling means faster distribution, implementation, and easier enforcement.

University users should be able to reference the CDN directly, or clone the repo locally. Documentation could also benefit greatly from this since pages of components could be spun up to reference the CDN and would immediately reflect changes in the standards.

# Implementation

Given that users will be using semantic HTML, we can start the process by designing our CSS around the base HTML elements/regions that we know every site will have.

* What will every header look like?
* What will every nav bar look like?
* What will every footer look like
* What do we want our basic font type to be?
	*  Font size?
	*  Letter Spacing?
	*  Weight
* What are our colors?
* Headers

Once we've defined the basics, what sorts of functional elements do we know every site will want?

* Button types
* Form fields
* etc..

We can define and style common elements, regions, and functional items without issue so long as we don't define a component's external spacing. The reason being that many of the available frameworks take care of spacing, and attempting to override or add our own spacing rules could create issues.(margins)

## Assumptions

1. Users will be using semantically correct HTML on their sites.
2. Users will be following University accessibility standards.

## Development Method

### Tools

SASS simplifies the nesting requirements of the solution, and will allow groups to define their color palette in a single location. Defining reusable items through SASS keeps us inline with the "write once, use everywhere" mentality and supports easy updates as standards change.

React - Allows us to define form and function in a self-contained component

NPM - Upload "ASU Web Standards" package to some package manager for easy inclusion

Github - Centrally hosted repo

AWS - Build process and CDN


### Layers

We'll tackle the problem by splitting up the rules into three different phases of development, with the goal of defining the most reusable CSS at the start and working our way towards rules and definitions that are harder to abstract. This should allow groups to start seeing changes immediately on commonly used items, and allow developers some logical progression during the creation process.

First we'll define rules that should appear immediately after including the theme, and gradually we'll make our way to actual definitions of components and their styles.

1. Semantically Correct HTML page using single tags for each region/element. _ie) html, body, header, footer, nav, button, a, h1, input, label, ul, li etc.._
2. Functionally different version of single tag elements _ie) call-to-action button, submit button, different uses for ul & li, etc.._
3. Complex page components built with several HTML tags, and non-semantic elements. This layer(phase) of development may include JS to implement desired functionality. _ie) heroes, banners, megamenu submenus, non-button buttons, non-checkbox checkboxes etc.._

Define baseline styles for #1, and then specific functional classes for #2. #3 requires HTML definitions for each component as well as associated CSS.

One of the big considerations will be to account for variances when drilling down into pages. By using a wrapper class without any inherent style on it's own, developers will be able to fragment the theme for more granular style implementation through their own component implementations.

Styles shouldn't make any assumptions about their surroundings, thus margin attributes should be avoided on the root tags of page components. ASU benefits greatly in this department because we are free to use Bootstrap for out layouts. Since Bootstrap handles placement for us we only need to worry about the components and their contents themselves.


### Phase 1

The work done during the first phase will serve as the base for the rest of the implementation and requires that its rules be tied directly to HTML tags. There will be no class references other than the external wrapper, and we want to support single-theme implementations as well as account for the poossibility of conflicts.

Notice that I'm defining "button" as well as ".asu-web-standard button". The CSS is defined like this to better handle issues between conflicting themes. For example, if button definitions were to conflict between subthemes a user could specify the wrapper class in a parent to assist with style application. This is an attempt to maximize ease of implementation, while still supporting a developers in side-stepping conflicts.

```
html, html.asu-web-standard {
	font: example;
	font-size: 1em;
}
h1, .asu-web-standard h1 {
	font-size: 1.6rem;
}
// General Button Default Behavior
button, .asu-web-standard button {
	background-color: maroon;
	color: white;
}

nav, .asu-web-standard nav {
	width: 100%;
	background-color: grey;
}
```

### Phase 2

The second layer is where we start to branch into the functional requirements of certain semantic elements. Most notably buttons or menu definitions.

For example, we know that the first unordered list inside of a page's "nav" will be reserved for the site's main menu. We can define the top-level attributes, but we can't proceed to define the submenus at this step since we'd be making assumptions outside of those previously defined.


```
// Call to Action Button
.asu-web-standard button.call-to-action {
	background-color: blue;
	color: white;
}
// Megamenu
.asu-web-standard nav ul:first-of-type {
	background: grey;
}
```


### Phase 3

This is where we begin to branch from the "inclusiveness" that the first two phases of development have in mind. It's at this point where we begin to define our own semantics for various types of components that the institutions knows it will want to support. This includes HTML as well as CSS.

Different platforms may handle the HTML differently but we want to define start defining basic requirements for the components to meet the desired standards. Some examples may include non-button buttons, hero images, calendars, etc..

With the HTML and CSS defined an organization will be able to supply a UI Kit for developers, and if done properly most of the rules may be imposable upon different HTML implementations of the same elements.

__Polymer JS__

I went back and forth on this one a lot. How do we best define the form, function and style of the components that we're going to use across all of our sites and apps?

Polymer JS allows us to do this easily by abstracting the more intensive pieces of Web Component development. In a single file, and with a littl knnow-how we can aggregate everything into a reusable and easy-to-understand component.

Example:

```
<link rel="import" href="../bower_components/polymer/polymer.html">
<link rel="import" href="../src/components/paper-button/paper-button.html">

<dom-module id="call-to-action">
  <template>
    <!-- Style -->
    <style>
      :host {
        background-color: cornflowerblue;
        color: white;
        border: 1px solid transparent;
        border-radius: 0.25em;
        cursor: pointer;
        display: inline-block;
        font-size: 1em;
        font-weight: normal;
        line-height: 1.44;
        margin-bottom: 0;
        padding: 0.375em 1.1875em;
        text-align: center;
        vertical-align: middle;
        white-space: nowrap;
      }
    </style>
    
    <!-- Template -->
    <a>{{label}}</a>
  </template>
  <!-- JS -->
  <script>
    Polymer({
      is: 'call-to-action',
      properties: {
        label: {
          type: String,
          value: ''
        }
      }
    });
  </script>
</dom-module>
```
There's a lot going on there. Some includes, styling, template, and script.

It's a simple example but with polymer we can support 2 way data binding on any custom element, and pass data into the component to tweak the functionality.

Because it's so close to a stock web component it will also scale across many types of implementations, Java apps included.

The implementation by non-polymer users is pretty simple as it only requires users to add the newly defined tag from the above code.

```
<call-to-action label="Join us now"></call-to-action>
```

Notice that the label is set to "Join us now". That value will be pulled into the template above and used to populate the call to action anchor.

Another Example:

```
<link rel="import" href="../bower_components/polymer/polymer.html">

<dom-module id="request-for-information">
  <template>
    <!-- Style -->
    <style>
      
    </style>
    
    <!-- Template -->  
    <form action="{{destination}}" method="post">
      <div>
        <label for="program">Program</label>
        <input id="program" name="Program">
      </div>
      <div>
        <label for="college">College</label>
        <input id="college" name="College">
      </div>
      <div>
        <label for="first">First Name</label>
        <input id="first" name="FirstName">
      </div>
      <div>
        <label for="last">Last Name</label>
        <input id="last" name="LastName">
      </div>
      <div>
        <label for="level">Prospect Level</label>
        <input id="level" name="ProspectLevel">
      </div>
      <div>
        <label for="email">Email</label>
        <input id="email" name="Email">
      </div>
      <div>
        <label for="phone">Phone</label>
        <input id="phone" name="Phone">
      </div>
      <div>
        <label for="birthdate">Birthdate</label>
        <input id="birthdate" name="Birthdate">
      </div>
      <div>
        <input type="submit" value="Request Info">
      </div>
    </form>
  </template>
  <!-- JS -->
  <script>
    Polymer({
      is: 'request-for-information',
      properties: {
        destination: {
          type: String,
          value: ''
        }
      }
    });
  </script>
</dom-module>
```
This is another simple example, and while it may lack styling it is still very neat. We can define forms, RFI in this case, and distribute them in the form of web components. If an endpoint exists (RFI API) then we can scale the RFI solution across all platforms!

This is a working example with a local copy of the RFI API, so users can actually generate and deploy this form with only a single tag as follows.

```
<request-for-information destination="http://localhost/git/jrounsav/webspark/asu_rfi/api/request"></request-for-information>
```

## Hosting & Deployment

A Github solution would fit well for all of the "central repo" requirments, as well as provide automated emails for subscribed users when changes go out.

A Github Pages implementation could allow an organization to define a "component page" or UI Kit in close proximity to the Web Standards definitions with no hosting cost. Alternatively, a UI Kit could be set up on the brandguide site.

Using AFS to host the assets would suffice however a build implementation would be difficult. Going full-cloud with AWS would be easy to implement and cost-effective. Once online the brandguide and any custom implementations could reference the CDN and instantly pull all changes as they're rolled out. AWS also makes it easy to trigger builds when commits reach Github, quickly deploying to their CDN.

Another good deployment option would be to publish the theme to a web package manager like Bower. This would allow users to quickly download the web standard styles to their working environment or include specific versions of the standards via some script in a build process.

## Notes

* Including other scss files for css generation: https://stackoverflow.com/questions/38709630/include-scss-file-in-another-scss-file
	* Here we can define a base SCSS file for the central platform agnostic repo, and another for Drupal specific considerations.

## Questions

Does it make sense to design the CSS for instant results as well as to account for conflicts?

If I'm a user with his own theme and I enable asu web standards, what should happen? It's the standard and should just work, correct?

Should the theme be designed at a higher specificity to override other frameworks? That would require extra work though, which could create trouble. Could it create trouble?