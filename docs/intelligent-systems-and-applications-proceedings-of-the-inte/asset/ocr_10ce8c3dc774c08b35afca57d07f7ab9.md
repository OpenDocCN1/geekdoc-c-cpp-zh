# # Analyzing Abstract Factory and Strategy Design Patterns using Design Structure Matrix: A Role-Playing Game Case

Wen-Tin Lee¹, Ting-Shao Chang¹, Chieh-Ting Tsai¹, William Chen², Eden Hsu²

Department of Software Engineering, National Kaohsiung Normal University¹ Innovative DigiTech-Enabled Applications & Services Institute IDEAS, Institute for Information Industry²

Email: wtlee@nknu.edu.tw¹, jo51112004@gmail.com¹, timfrom2007@gmail.com¹, williamchen@iii.org.tw², eden@iii.org.tw²

# ## Abstract

Design patterns provide valuable knowledge for resolving design problems. Applying design patterns to design models in the design phase can increase the flexibility, extendibility, and maintainability of a software system. However, research analyzing methods for visualization and understanding the differences between software design models with and without design patterns is scant. This study used the design structure matrix (DSM) to analyze the relationships between class diagrams in role-playing games. DSM partitioning analysis indicated that the modularization, extendibility, and maintainability of software design models improved after applying abstract factory and strategy design patterns to class diagrams. The approach proposed in this study can help pattern users visualize design patterns and improve understanding of the design models of a software system.

**Keywords:** design patterns, software design visualization, design structure matrix, role-playing game

# # 1 Introduction

Design patterns [3][6], which provide valuable knowledge for resolving design problems, have been widely applied in software development to improve the flexibility, extendibility, and maintainability of software systems. However, research analyzing methods for visualization and understanding the difference between software design models with and without design patterns is scant [5].

Role-playing games (RPGs) are a widely played game genre with a broad range of distinctive career and occupational settings. Each career in an RPG possesses unique characteristics such as equipment types and specific skills. If RPG programs are not written systematically, the code and system become disordered and difficult to maintain.