# Micro-grid Design Modeling and Prototyping

Hung-Lin Chao and Pao-Ann Hsiung

Department of Computer Science and Information Engineering, National Chung Cheng University, Taiwan

E-mail:pahsiung@cs.ccu.edu.tw

**Abstract.** Smart grid is one of solutions of global warming and shortages of energy, which is an important issue that the world is facing seriously in the last decade. The governments devote to developed and researched green resources technologies to mitigate the effects of those problems. A smart grid is composed of numerous Micro Grids, each micro-grid allows the integration of distributed renewable energy resources into the conventional electricity distribution power grid such that the goals of reduction in power cost and in environment pollution can be met through an intelligent and efficient matching between power generators and power loads. However, renewable energy resources are hard to provide a reliable power supply between micro grids. In this case, renewable energy is difficult to fair distribute to all micro grids. In this paper, we propose a multi-agent system based smart grid framework, which not only provides a fair energy allocation mechanism for micro grids, but also implemented a simulation environment for real smart grid operation. We adopted the Java Agent DEvelopment Framework (JADE) to simulate the multi-agent based micro grids, and use Matlab/Simulink simulation platform for design and implement power generators and power loads.

**Keywords:** Smart Grid, Micro-Grid, Energy Storage, Energy Distribution.

# ## 1 Introduction

With the progress of technology, the electricity industry consumes large amounts of natural resources (such as fossil fuels, coal, gas and oil) since the industrial revolution in the 18th century. The global warming and shortages of natural resources are the greatest challenge facing humanity today. Thus, the government is expect to adopt the intelligent and efficient Smart Grid (SG) to solve those problems. For example, the U.S. has passed an ARRA2009 (American Recovery and Reinvestment Act of 2009, ARRA 2009)[ARRA09] to invest of $60 billion in green research and development. This investment results prove that the green researches are the future looked bright.

Traditional power grid is usually generated electricity by the large scale power station, such as coal-fired power station, hydraulic power and nuclear power plant, which also called the centralized power plant. It is responsible for satisfied the power demand of a large field. The downside of those power generation may