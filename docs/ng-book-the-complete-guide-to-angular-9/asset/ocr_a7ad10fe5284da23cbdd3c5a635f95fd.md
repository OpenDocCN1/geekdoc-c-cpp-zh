# Converting an AngularJS 1.x App to Angular

If you've been using Angular for a while, then you probably already have production AngularJS 1 apps. Angular is great, but there's no way we can drop everything and rewrite our entire production apps in Angular. What we need is a way to incrementally upgrade our AngularJS 1 app. Thankfully, Angular has a fantastic way to do that.

The interoperability of AngularJS 1 (ng1) and Angular (ng2) works really well. In this chapter, we're going to talk about how to upgrade your ng1 app to ng2 by writing a hybrid app. A hybrid app is running ng1 and ng2 simultaneously (and we can exchange data between them).

# Peripheral Concepts

When we talk about interoperability between AngularJS 1 and Angular, there's a lot of peripheral concepts. For instance:

**Mapping AngularJS 1 Concepts to Angular:** At a high level, ng2 Components are ng1 directives. We also use Services in both. However, this chapter is about using both ng1 and ng2, so we're going to assume you have basic knowledge of both. If you haven't used ng2 much, checkout the chapter on How Angular Works before reading this chapter.

**Preparing ng1 apps for ng2:** AngularJS 1.5 provides a new .component method to make “component-directives”. .component is a great way to start preparing your ng1 app for ng2. Furthermore, creating thin controllers (or banning them altogether⁴⁰) is a great way to refactor your ng1 app such that it's easier to integrate with ng2.

Another way to prepare your ng1 app is to reduce or eliminate your use of two-way data-binding in favor of a one-way data flow. In-part, you'd do this by reducing

40 http://teropa.info/blog/2014/10/24/how-ive-improved-my-angular-apps-by-banning-ng-controller.html