# # Summary

UIView s provide the components your users see and interact with. As this chapter shows, even in their most basic form, UIView s offer incredible flexibility and power. You have discovered how to use views to build up elements on a screen, retrieve views by tag or name, and introduce eye-catching animation. Here's a collection of thoughts about the recipes you saw in this chapter that you might want to consider before moving on:

+   - When you're dealing with multiple views, hierarchy should always remain in your mind. Use your view hierarchy vocabulary to take charge of your views and always present the proper visual context to your users.

+   - Don't let the Core Graphics/UIKit center dichotomy stand in your way. Use functions that help you move between these structures to produce the results you need, especially when you're working with simple views that don't use transforms.

+   - Make friends with tags, whether numeric or custom nametags. They provide immediate access to views in the same way that a program's symbol table provides access to variables. They are not evil or wrong, and they can play a useful role in your development vocabulary.

+   - Take control of transforms. They're just math. Transforms shouldn't keep you from retrieving information about your views, whether determining the current rotation or scaling value, or the position of your view's corners. Transforms provide incredible power in many iOS development arenas, and the recipes in this chapter add tweaks that ensure that the information and control you need are ready to use when you need them.

+   - Blocks are wonderful. Use them to simplify your life, your code, and your animations.

+   - Animate everything. Animations don't have to be loud, splashy, or badly designed. The iOS SDK's strong animation support enables you to add smooth transitions between user tasks. The iOS experience is characterized by subtle, short, smooth transitions.

+   - Much of this chapter focuses on direct view hierarchies and placement, for when you take charge of view layout yourself. Read about declarative constraints and Auto Layout in Chapter 5 for a better, more powerful way to manage your view layouts.