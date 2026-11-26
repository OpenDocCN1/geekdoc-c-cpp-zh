

| Section | Title | Page |
|---------|-------|------|
| 1 | 简介 | 2 |
| 2 | 预期和不太可能的变更 | 3 |
| 2.1 | 预期变更 | 3 |
| 2.2 | 不太可能的变更 | 3 |
| 3 | 模块层次结构 | 4 |
| 4 | 需求与设计之间的连接 | 4 |
| 5 | 模块分解 | 5 |
| 5.1 | 硬件隐藏模块 (M1) | 5 |
| 5.2 | 行为隐藏模块 | 5 |
| 5.2.1 | 输入格式模块 (M2) | 5 |
| 5.2.2 | 输入格式模块 (M3) | 6 |
| 5.2.3 | 输入格式模块 (M4) | 6 |
| 5.2.4 | 计算相关模块 (M5) | 6 |
| 5.2.5 | 另一个计算相关模块 (M6) | 7 |
| 5.2.6 | 控制模块 (M7) | 7 |
| 5.3 | 软件决策模块 | 7 |
| 5.3.1 | 数据结构模块 (M8) | 7 |
| 5.3.2 | 求解器模块 (M9) | 7 |
| 5.3.3 | 绘图或可视化模块 (M10) | 8 |
| 6 | 可追溯性矩阵 | 8 |
| 7 | 模块间使用层次结构 | 9 |

图 2.4: 提议的 MG 目录。

with equations. The specification needs to clearly define all parameters, since an unclear description of the parameters is one cause of reusability issues for libraries [65]. To assist with interface design, one can take inspiration from the common design idioms for the structures of set, sequence and tuple [75, p. 82-83]. In addition, the designer should keep in mind the following interface quality criteria: consistent, essential, general, minimal and opaque [75, p. 83].

### 2.2.6 代码

Comments can improve understandability, since comments “aid the understanding of a program by briefly pointing out salient details or by providing a larger-scale view of the proceedings” [82]. Comments should not describe details of how an algorithm is implemented, but instead focus on what the algorithm does and the strategy behind it. Writing comments is one of the best practices identified for scientific software by Wilson et al. [117]. As said by Wilson et al., scientific software developers should aim to “write programs for people, not computers” and “[t]he best way to create and maintain reference documentation is to embed the documentation for a piece of software in that software” [117]. Literate Programming (LP) [84] is an approach that takes these ideas to their logical conclusion.

### B.6.2 计算 $h_c$、$h_g$ 和 $T_S$

Using this clad conductivity ($k_c$), we compute the heat transfer coefficient ($h_c$) and the gap conductance ($h_g$) as DD18 and DD19 of the SRS, respectively. That is,

```
$h_c = \frac{2k_c h_b}{2k_c + r_b h_b}$, (B.23)
$h_g = \frac{2k_c h_p}{2k_c + r_g h_p}$, (B.24)
```

```
21 (Calculation of heat transfer coefficient ($h_c$) and the gap conductance ($h_g$) 21) ≡
*h_c = (2 * (k_c) * (s + h_b)) / ((2 * (s * k_c)) + (*tau_a_c * (s + h_b)));
*h_g = (calculation of gap conductance */
*h_g = (2 * (k_c) + (*tau_p_g)) / ((2 * (*tau_d_c)) + (*tau_a_c * (s + h_p)));
This code is used in chunks 15 and 60.
```

图 2.5: 文学化代码文档示例。

LP was introduced by Knuth [84]. The central idea is that “...instead of imagining that our main task is to instruct a computer what to do, let us concentrate rather on explaining to human beings what we want a computer to do” [84, pg. 99]. When using LP, an algorithm is refined into smaller, simpler parts. Each of the parts is documented in an order that is natural for human comprehension, as opposed to the order used for compilation. In a literate program, documentation and code are maintained in one source. The program is written as an interconnected “web” of “chunks” [84]. LP can be used as a strategy for improving verifiability, understandability and reproducibility for scientific software. One example of a commonly used LP tool is Sweave [86]. (This tool is discussed further in Section 2.4.1.) Other examples of LP in scientific software include a validated ODE solver [90] and a photorealistic renderer [97].

Figure 2.5 shows a sample of literate code documentation drawn from a program to analyze heat transfer in a nuclear reactor fuel pin [103]. The example shows how documentation and code can be interleaved. The excerpt begins with the mathematical formulae for the heat transfer coefficients and ends with the actual C code used for their calculation. By having the theory and the code side by side in this manner, a human reviewer will have an easier time verifying the code implements the theory. The excerpt also illustrates how LP automatically manages chunk numbering and referencing.

### 2.2.7 用户手册

The presence of a user manual will have a direct impact on quality. The quality of usability in particular benefits from a user manual, especially if the manual includes a getting started tutorial and fully explained examples. A user manual also benefits installability, as long as it includes linear installation instructions. Advice for writing user manuals and technical instructions can be found in technical writing texts [115]. The seismology software Miness [60] provides a good example of a user manual for scientific software.

### 2.2.8 工具支持

Scientific software developers should use tools for issue tracking and version control. Issue tracking is considered a central quality assurance process [56]. Commercial issue trackers, such as Jira, are available, along with free tools such as iTracker, Roundup, GitHub and Bugzilla [78]. For version control, frequently recommended tools are Subversion [98] and Git [87]. Version control tools can support reproducibility, since they are able to record development information as the project progresses. Davison [63] recommends more flexible and powerful automated reproducibility tools, such as Sumatra [64] and Madagascar [70]. Issue tracking and version control tools should be employed for all of the documents mentioned in the preceding sections.

Tool use for code documentation falls on a continuum between no tool use, all the way up to full LP (discussed in Section 2.2.6). In between these extremes there are code documentation assistants such as Javadoc, Doxygen, Sphinx and publish for MATLAB. These tools can be thought of as code first, then documentation. LP flips this around with documentation first, then code. Tools for LP include cweb, noweb, FunnelWeb and Sweave.

Tools also exist to make the testing phase easier. For functional testing, unit testing frameworks are popular. A unit testing framework has been developed for most programming languages. Examples include JUnit (for Java), Cppunit (for C++), CUnit (for C), FUnit (for FORTRAN), and PyUnit (for Python). For nonfunctional testing related to performance, one can use a profiler to identify the real bottlenecks in performance [117]. A powerful tool for dynamic analysis of code is Valgrind. The specific choices of tools for a given project should be documented in the V&V plan (Section 2.2.4).

### 2.3 示例：太阳能水加热罐

This section provides highlights of the documentation produced via a rational document driven process for a software program called SWHS. This program simulates a Solar Water Heating System (SWHS) incorporating Phase Change Material (PCM) [100]. Tanks are sometimes designed with PCM to reduce the tank size over a water only tank. Incorporating PCM reduces tank size since PCM stores thermal energy as latent heat, which allows higher thermal energy storage capacity per unit weight. Figure 2.6

