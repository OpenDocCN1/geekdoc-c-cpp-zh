Finally, the last sections of Chap. 17 are devoted to **nonlinear regression**. This approach is designed to compute a least-squares fit of a nonlinear equation to data.

In **Chap. 18**, the alternative curve-fitting technique called **interpolation** is described. As discussed previously, interpolation is used for estimating intermediate values between precise data points. In Chap. 18, polynomials are derived for this purpose. We introduce the basic concept of polynomial interpolation by using straight lines and parabolas to connect points. Then, we develop a generalized procedure for fitting an nth-order polynomial. Two forms are presented for expressing these polynomials in equation form. The first, called **Newton’s interpolating polynomial**, is preferable when the appropriate order of the polynomial is unknown. The second, called the **Lagrange interpolating polynomial**, has advantages when the proper order is known beforehand.

The next section of Chap. 18 presents an alternative technique for fitting precise data points. This technique, called **spline interpolation**, fits polynomials to data but in a piecewise fashion. As such, it is particularly well-suited for fitting data that is generally smooth but exhibits abrupt local changes. Finally, we provide a brief introduction to multidimensional interpolation.

**Chapter 19** deals with the Fourier transform approach to curve fitting where periodic functions are fit to data. Our emphasis in this section will be on the **fast Fourier transform**. At the end of this chapter, we also include an overview of several software packages that can be used for curve fitting. These are Excel, MATLAB, and Mathcad.

**Chapter 20** is devoted to engineering applications that illustrate the utility of the numerical methods in engineering problem contexts. Examples are drawn from the four major specialty areas of chemical, civil, electrical, and mechanical engineering. In addition, some of the applications illustrate how software packages can be applied for engineering problem solving.

Finally, an epilogue is included at the end of Part Five. It contains a summary of the important formulas and concepts related to curve fitting as well as a discussion of trade-offs among the techniques and suggestions for future study.

# ## PT5.3.2 Goals and Objectives

**Study Objectives.** After completing Part Five, you should have greatly enhanced your capability to fit curves to data. In general, you should have mastered the techniques, have learned to assess the reliability of the answers, and be capable of choosing the preferred method (or methods) for any particular problem. In addition to these general goals, the specific concepts in Table PT5.3 should be assimilated and mastered.

**Computer Objectives.** You have been provided with simple computer algorithms to implement the techniques discussed in Part Five. You may also have access to software packages and libraries. All have utility as learning tools.

Pseudocode algorithms are provided for most of the methods in Part Five. This information will allow you to expand your software library to include techniques beyond polynomial regression. For example, you may find it useful from a professional viewpoint to have software to implement multiple linear regression, Newton’s interpolating polynomial, cubic spline interpolation, and the fast Fourier transform.