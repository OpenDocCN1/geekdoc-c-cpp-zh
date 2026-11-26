situation consists of two object constellations. The first one models the manipulator in a free position in the workspace (instance number “0” is assigned to this object constellation → “MP_1_0”). The second object constellation models the already opened fridge containing the meal tray (“Fr1-Mt1_0”). The two OCs are connected via the assembly COP “GraspObjectInContainer(MP_1, Mt1, Fr1)”. If physically possible, a complementary disassembly operator is assigned to model the reverse operation for re-usage of the PS_1 in another scenario context. In this case this is the COP “DepartFromContainer(MP_1, Mt1, Fr1)”. The assembled object constellation is depicted on the bottom left side and the associated abstract planning symbol is “Fr1-MP_1-Mt1_0”. Due to the associated symbolic facts, which are imposed within the object constellation by the post-condition facts of the COP, the pictographic representation is rendered so that the manipulator grasps the meal tray in the fridge.

Besides assembly and disassembly operators, the And/Or-Net syntax provides operators modeling the internal state transition (IST) of object constellations (IST COPs). IST COPs are applied when the physical contact state of the involved objects is not changed. From the viewpoint of planning on abstract level, objects being in close relative locations to each other are considered to be in a physical contact situation. Therefore, the IST COP “GetObjectOutside(MP_1, Mt1, Fr1, InsertLoc)” is applied to transform the OC “Fr1-MP_1-Mt1_0” on the left side into the OC “Fr1-MP_1-Mt1_1” on the right side. Finally, the COP “MoveObjectFromRelLoc(MP_1, Mt1, Fr1, InsertLoc)” models the disassembly operation and results in two object constellations which model the target situation of this abstract process-structure: “Fr1_0” is the empty fridge and “MP_1-Mt1_0” is the manipulator with the gripped meal tray in a free position in the work space.

To be able to develop and verify the three levels of process-structures independently, i. e. in a modular manner, the consistency of task-knowledge on all levels has to be assured. This is achieved with common building blocks of the different process-structures as shown in the decomposition chain in Table 2. The common elements are the interfaces to the next level of process-structures. The important interfacing elements between PS_A and PS_E are the pre- and post-condition facts of the COP to be decomposed as PS_E in the next process step. For the COP “GraspObjectInContainer” the facts are shown in Table 4.

| Pre-Facts | Post-Facts |
| :--- | :--- |
| HoldsNothing(Manipulator) = True | HoldsNothing(Manipulator) = False |
| IsInFreePos(Manipulator) = True | IsInFreePos(Manipulator) = False |
| - | IsGripped(Manipulator, Object) = True |
| ContainerAccessible(Container) = True | - |
| IsInsideContainer(Object, Container) = True | - |

Table 4. Pre- and Post facts of COP “GraspObjectInContainer(Manipulator, Object, Container)”

# 3.3 FRIEND:Process step 3: Configuration of elementary process-structures

In the third process step, each composed operator (COP) of an abstract process-structure (PS_A) is decomposed into an elementary process-structure (PS_E). To achieve user-friendly configuration of PS_E, configurable function blocks are assembled to function block networks (FBN). Each function block models a reactive robot system operation, also called skill. A