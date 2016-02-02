#Usage

It's very simple to add keyboardAnimator in your project. To make the process more easier, you got to get knowing that how it works. There are four steps (4th step is optional).

1. [Initializing KeyboardAnimator](https://github.com/ratulSharker/Keyboard-Animator/wiki/Usage#1-initializing-keyboardanimator).
2. [Registering KeyboardAnimator](https://github.com/ratulSharker/Keyboard-Animator/wiki/Usage/_edit#2-registering-keyboardanimator)
3. [Unregistering KeyboardAnimator](https://github.com/ratulSharker/Keyboard-Animator/wiki/Usage/_edit#3-unregistering-keyboardanimator)
4. [Configuring KeyboardAnimator](https://github.com/ratulSharker/Keyboard-Animator/wiki/Usage/_edit#4-configuring-keyboardanimator)

##1. Initializing KeyboardAnimator
There two kind of initializer for KeyboardAnimator, implicit or explicit. In implicit initializer you don't need to pass `target` UITextFields / UITextViews. We will shortly define what the `target`. There are two initializer as follows

```obj-c
//    This is the simple initializer of the keyboard animator.
//    To initialize properly provide an NSArray of UITextField and the UIView object which will be actually animated.
//    For most of the case, animatedView param will be the ViewController's self.view
-(id)initKeyboardAnimatorWithTextFieldArray:(NSArray*)tf
                   AndWhichViewWillAnimated:(UIView*)view
                          bottomConstraints:(NSArray*)bottomConstraints
                       nonBottomConstraints:(NSArray*)nonBottomConstraints;
``` 
In this initializer, we don't need to explicitly tell that, for which `UITextField` / `UITextView` upto which `UITextField` / `UITextView` the `View` should animate. For the first initializer, target is self. For example i have 3 textField named tfA, tfB, tfC. If we use this initializer then view will animate upto tfA if tfA is the first-responder & tfB will animate if tfB is first-responder and so on. So the target is self, whoever the first-responder is.


**Another initializer is as follows**
```obj-c
//    This is little bit complex initialization
//    where we will provide a two NSArray where. Two parameters named textFields & targetTextFields
//    The first array is the responsible textField, for whom the elevation will occur. The second will be targeted text field, upto
//    which the elevation will occur.

//    for example, say we have 3 UITextFields named TF1, TF2, TF3 and they are placed in the GUI as following
//
//      |---------|
//      |---TF1---|
//      |---TF2---|
//      |---TF3---|
//      |---------|
//
//    And we want to animate the keyboard just under the TF3 for every UITextFields.
//
//    To get this kind of functionality, we may use this initializer.
//    To achieve the discussed result we will initializer as following :
//
//  @param textFields
//      @[TF1, TF2, TF3]
//
//
//  @param targetTextField
//      @[TF3, TF3, TF3]
//
//  here textFieldMapping's key will be all the UITextField which we are interested to animate,
//  and value of those key's will be the resulting animated UITextField. So here for all UITextField
//  we will animate upto TF3.
-(id)initKeyboardAnimatorWithTextField:(NSArray*)tf
                   withTargetTextField:(NSArray*)targetTf
              AndWhichViewWillAnimated:(UIView*)animatedView
                     bottomConstraints:(NSArray*)bottomConstraints
                  nonBottomConstraints:(NSArray*)nonBottomConstraints;
```
In this initializer, we can specify for which `UITextField`/ `UITextView`, upto which target we should animate. The scenario is little lengthy to describe. It's already described in the comment.


##2. Registering KeyboardAnimator
To listen to the keyboard appearance, here a notification is listened declared in the [UIWindow](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIWindow_Class/index.html). These are not set when anyone initialize the KeyboardAnimator. They are needed to do manually. For that reason a public method is declared in the KeyboardAnimator as follows

```obj-c
//    Add a simple notification on keyboard change UIKeyboardDidShowNotification & UIKeyboardDidHideNotification
//    notification. These notification will trigger when keyboard will appear and disappear.
//    It is recommended to call this method in the viewWillAppear / viewDidAppear method of the UIViewController
-(void)registerKeyboardEventListener;
```

the best practise is to register the keyboardAnimator in the `-(void)viewWillAppear:(BOOL)animated` or `-(void)viewDidAppear:(BOOL)animated` method of the designated extended `ViewController`.

##3. Unregistering KeyboardAnimator
As the Registering is done manually, there is a method to manually unregister the KeyboardAnimator from listening the keyboard events. Its declared as follows

```obj-c
//    Adding a notification change listener add a overhead. Before getting out from the target viewController, you
//    must clean up the mess. Thats why this function will help you to remove the keyboard change notification.
//    It is recommended to call this method in the viewWillDisappear / viewDidDisappear of the UIVIewController
-(void)unregisterKeyboardEventListener;
```

as the best practise of registering, unregistering should be done reversely. That means if you registered in `-(void)viewWillAppear:(BOOL)animated` then unregister it from `-(void)viewWillDisappear:(BOOL)animated` & if you register in `-(void)viewDidAppear:(BOOL)animated` then unregister it from `-(void)viewDidDisappear:(BOOL)animated`. Thats maintaining the consistency of the usage of KeyboardAnimator.

##4. Configuring KeyboardAnimator
There are several method to configure the KeyboardAnimator as you want. **Keep in mind that they are always optional, if you do not configure these property they will initiate with the initial static values.** There are declared as follows

```obj-c
//    keep in mind, except you set these following
//    properties, default value declared in the macro
//    will be used. macros are declared at the first
//    of this file

//    set the time interval of keyboard is moving up
//    it wont make keyboard appear faster, otherwise
//    it will animate the corresponding view according to the given time
-(void) setKeyboardUpAnimationDuration:(NSTimeInterval)uptimeInterval;

//    set the time interval of keyboard moving down
//    it wont make the keyboard disappear faster, otherwise
//    it will animate the corresponding view according to the given time
-(void) setKeyboardDownAnimationDuration:(NSTimeInterval)downTimeInterval;

//    set spacing between the keyboard and the targeted textField
-(void) setSpacingBetweenKeyboardAndTargetedTextField:(CGFloat)spacing;


//    set the action which will fire the animation up
//
//    NB :: to apply effectively set the value before "registerKeyboardEventListener"
//          if the case is such that, need a dynamic effect, you should unregister the event listerner
//          using "unregisterKeyboardEventListener" then re-register using "registerKeyboardEventListener"
//          after calling this method
//
//    @param animateUpEvent
//      valid values for animateUpEvent are
//      1. UIKeyboardDidShowNotification
//      2. UIKeyboardWillShowNotification
-(void) setKeyboardUpAnimationOn:(NSString*)animateUpEvent;


//    set the action which will fire the animation down
//
//    NB :: to apply effectively set the value before "registerKeyboardEventListener"
//          if the case is such that, need a dynamic effect, you should unregister the event listerner
//          using "unregisterKeyboardEventListener" then re-register using "registerKeyboardEventListener"
//          after calling this method
//
//    @param animateDownEvent
//      valid values for animateUpEvent are
//      1. UIKeyboardDidHideNotification
//      2. UIKeyboardWillHideNotification
-(void) setKeyboardDownAnimationOn:(NSString*)animateDownEvent;
```
They are heavily commented for your understanding. 

If you feel any inconsistency feel free to look in the example programme, so that you can have a look how they are used.
