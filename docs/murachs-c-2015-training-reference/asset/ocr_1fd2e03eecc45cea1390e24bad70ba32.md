# How to detect and correct syntax errors

As you enter code, Visual Studio checks the syntax of each statement. If a syntax error, or build error, is detected, Visual Studio displays a wavy line under the code in the Code Editor. In the Code Editor in figure 3-7, for example, you can see the lines under txtPercent and txtAmount.

If you place the mouse pointer over the code in error, a brief description of the error is displayed. In this case, the error message indicates that the name does not exist. That’s because the names entered in the Code Editor don’t match the names used by the Form Designer. If the names are correct in the Form Designer, you can easily correct these errors by editing the names in the Code Editor. In this figure, for example, the names of the text boxes should be txtDiscountPercent and txtDiscountAmount.

If the Error List window is open as shown in this figure, any errors that Visual Studio detects will also be displayed in that window. If the Error List window isn’t open, you can display it using the View➤Error List command. Then, you can jump to the error in the Code Editor by double-clicking on it in the Error List window.

When you’re first getting started with C#, you will inevitably encounter a lot of errors. As a result, you may want to keep the Error List window open all the time. This makes it easy to see errors as soon as they occur. Then, once you get the hang of working with C#, you can conserve screen space by using the Auto Hide button so this window is only displayed when you click the Error List tab at the lower edge of the screen.

If you need additional help determining the cause of a syntax error, you can use Visual Studio 2015’s new live code analysis feature. To use this feature, you can click the light bulb or link that appear when you place the mouse pointer over the error to display a list of potential fixes. Then, you can highlight a fix to preview the changes that will be made, and you can press the Enter key to apply the fix. Alternatively, you can click on a fix to apply it.

By the way, Visual Studio isn’t able to detect all syntax errors as you enter code. Instead, some syntax errors aren’t detected until the project is built. You’ll learn more about building projects later in this chapter.