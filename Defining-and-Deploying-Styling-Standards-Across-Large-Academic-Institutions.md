# Synopsis

Arizona State University is a huge academic institution with hundreds of sub-organizations and departments. Each of the smaller entities have various use cases requiring the deployment of websites or applications in order to assist them in their completion of the University mission.

Left unchecked, exponential growth on the internet can lead to currrent and prospective students having a fragmented perception of the University.

We want to improve the public perception of our institution by providing a unified experience across all online applications and websites.

In this document I will attempt to lay out an efficient processes for deploying defined web standards across a large organization that uses a variety of platforms for as many use cases.

## Current State

The University has a committee responsible for defining a set of Web Standards that all sub-organizations need to follow. This is necessary for improving the public perception of the institution, but the process of deploying mandated changes can be slow moving and difficult to implement.

Standards are decided upon but the implementation by other groups is always site or app specific which means that there is serious duplication of work going on throughout the University. Larger organizations may not see this as a problem, however the cost of development and implementation by smaller orgs can be serious.

Even for ASU's central development group new standards can be difficult to roll out and even more so for the University brandguide.

How many thousands of hours are wasted in chasing the proper implementation of web standards across the University?

The standards themselves aren't versioned or well enforced, and update notifications are almost non-existent for people who don't have a direct line to UTO or the Marketing Hub.

We want to build an efficient, healthy environment for employees & students across the university to reference a centralized, accessible, extensible, and understandable resource for Web Standards.

Done properly, we can create a fun and efficient environment for developers to consume and contribute to the University's image. We can account for a majority of the requirements that the sub-organizations and departments have on their platforms, and we can build a development ecosystem that allows for easy optimization of the Web Standards to improve the student experience.


## How to Web Standardize?

Let's unpack that question.

__How do you write standards so that they can be consumed across a variety of platforms and applications?__ Large organizations need to understand that different deployments may implement various HTML components differently, and that each case may have its own theming implemented for elements that may not be accounted for in the standards. The rules should be designed in a fashion that allows a variety of developers to implement a single base library with relatively little impact one custom elements other than the implementation of Web Standards. 

__Possible Solution__: Self-contained component-based rules, with a wrapper class that allows implementers to fragment the standards theme so that it doesn't conflict with custom items in their application that may fall out of the defined standards.

Other than existing in a semantically correct HTML page, components shouldn't make any assumptions about the placement of elements around them. This means no margins on the root of a component!.

Designing with that in mind should allow developers to write reusable rules for elements to be placed anywhere by anyone who would like to use them.

__How do you distribute the standards across a large academic institution? How do you do it quickly?__ The solution will need to be centralized and easily available to the public. A change to the standards should quickly roll out and be available for use by other development groups.

__Possible Solution__: A centrally located & version-controlled repository, linked to a CDN that refreshes when changes are made. A central source for mandated styling means faster distribution, implementation, and easier enforcement.

University users should be able to reference the CDN directly, or clone the repo locally. Documentation could also benefit greatly from this since pages of components could be spun up to reference the CDN and would immediately reflect changes in the standards.

## Assumptions

1. Users will be using semantically correct HTML on their sites.
2. Users will be following University accessibility standards.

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

## Implementation

> This needs to be expanded on further.
> Give level 1 and 3 examples, as well as how a user might "fragment" the theme implementation.

### Development Method

We'll tackle the styling by defining rules for the following three layers of a theme.

1. Semantically Correct HTML page using single tags for each region/element. _ie) html, body, header, footer, nav, button, a, h1, input, label, ul, li etc.._
2. Functionally different version of single tag elements _ie) call-to-action button, submit button, different uses for ul & li, etc.. _
3. Complex page components built with several HTML tags, and non-semantic elements _ie) heroes, banners, megamenu submenus, non-button buttons, non-checkbox checkboxes etc.._

Define baseline styles for #1, and then specific functional classes for #2. #3 requires HTML definitions for each component as well as associated CSS.

My proposed system would use a wrapper class around semantic HTML elements at a top level, and the same including the use of pseudoselectors like __":first"__ when trying to focus of specific elements.

```
.asu-web-standard button.call-to-action {
	background-color: blue;
	color: white;
}
.asu-web-standard nav ul:first-of-type {
	height: 57px;
	background: grey;
}
```

One of the big considerations will be account for variances when drilling down into pages. By using a wrapper class without any inherent style on it's own, developers will be able to fragment the theme for more granular style implementation through their own component implementations.

Styles shouldn't make any assumptions about their surroundings, thus margin attributes should be avoided on the root tags of page components.

ASU benefits greatly in this department because we are free to use Bootstrap for out layouts. Since Bootstrap handles placement for us we only need to worry about the components and their contents themselves.

### Hosting & Deployment

A Github solution would fit well for all of the "central repo" requirments, as well as provide automated emails for subscribed users when changes go out.

A Github Pages implementation could allow an organization to define a "component page" or UI Kit in close proximity to the Web Standards definitions with no hosting cost. Alternatively, a UI Kit could be set up on the brandguide site.

Using AFS to host the assets would suffice however a build implementation would be difficult. Going full-cloud with AWS would be easy to implement and cost-effective. Once online the brandguide and any custom implementations could reference the CDN and instantly pull all changes as they're rolled out. AWS also makes it easy to trigger builds when commits reach Github, quickly deploying to their CDN.

## Notes

* Including other scss files for css generation: https://stackoverflow.com/questions/38709630/include-scss-file-in-another-scss-file
	* Here we can define a base SCSS file for the central platform agnostic repo, and another for Drupal specific considerations.


## Distribution

~~A centrally hosted Github repo would be easy and cost effective to set up. It is maintainable, easily referenced, can be displayed through Github Pages, which (when leveraged properly) could make any new changes immediately viewable and referenceable by the rest of the University. As Daniel said, sort of like a UI kit.~~
