
It is also possible to express such an epipole geometry in homogeneous coordinates in terms \(\tilde{E}_1\) and \(\tilde{E}_2\) :

```
\(\tilde{E}_1 = (E_{1x}, E_{1y}, 1)^T \text{ and } \tilde{E}_2 = (E_{2x}, E_{2y}, 1)^T\) (24)
```

One of the main parameters of an epipolar geometry is the fundamental Matrix H (which is \(\Re \in 3x3\)). In reference to the H matrix, it conveys most of the information about the relative position and orientation (t,R) between the two different views. Moreover, the fundamental matrix H algebraically relates corresponding points in the two images through the Epipolar Constraint. For instance, let the case of two views of the same 3-D point \(X_w\), both constrained by their relative position and orientation (t,R) and the internal, hence H is evaluated in terms of \(K_1\) and \(K_2\), representing extrinsic camera parameters, (Gian et al, 2004) :

```
\(H = K_2^{-T}(t) RK_1^{-1}\) (25)
```

In such a similar case, a 3-D point \((X_w)\) is projected onto two image planes, to points \((m_s)\) and \((m_r)\), as to constitute a conjugate pair. Given a point \((m_r)\) in left image plane, its conjugate point in the right image is constrained to lie on the epipolar line of \((m_r)\). The line is considered as the projection through \(C_2\) of optical ray of \(m_r\). All epipolar lines in one image plane pass through an epipole point.

This is a projection of conjugate optical centre: \(\tilde{E}_1 = \tilde{P}_2 \begin{pmatrix} e_1 \\ 1 \end{pmatrix}\). Parametric equation of epipolar line of \(\tilde{m}_i\) gives \(m_2^T = \tilde{E}_2 + \lambda P_2 P_2^{+T} \tilde{m}_i\). In image coordinates this can be expressed as:

```
\((u) = (m_2)_1 = \begin{pmatrix} (\tilde{e}_2)_1 + \lambda(\tilde{v})_1 \\ (\tilde{e}_2)_3 + \lambda(\tilde{v})_3 \end{pmatrix}\) (26)
```

```
\((v) = (m_2)_2 = \begin{pmatrix} (\tilde{e}_2)_2 + \lambda(\tilde{v})_2 \\ (\tilde{e}_2)_3 + \lambda(\tilde{v})_3 \end{pmatrix}\) (27)
```

Here \(\tilde{v} = P_2 P_2^{+T} \tilde{m}_i\) is a focal plane operator extracting the (i\(^{th}\)) component from a vector. When \((C_r)\) is in the focal plane of right camera, the right epipole is an infinity, and the epipolar lines form a bundle of parallel lines in the right image. Direction of each epipolar line is evaluated by derivative of parametric equations listed above with respect to \((\lambda)\) :

```
\((\frac{du}{d\lambda}) = \begin{pmatrix} [(\tilde{v})_1[\tilde{e}_2]_3 - [\tilde{e}_2]_1[\tilde{v}]_3] \\ ((\tilde{e}_2)_3 + \lambda[\tilde{v}]_3)^2 \end{pmatrix}\) (28)
```

```
\((\frac{dv}{d\lambda}) = \begin{pmatrix} [(\tilde{v})_2[\tilde{e}_2]_3 - [\tilde{e}_2]_2[\tilde{v}]_3] \\ ((\tilde{e}_2)_3 + \lambda[\tilde{v}]_3)^2 \end{pmatrix}\) (29)
```

![](img/0d4685a922a097ef5678003d775e0a5f_449_0.png)

Fig. 4. Camera image frame (Epipolar Geometry)

The epipole is projected to infinity once \((\hat{E}_3)_1 = 0\). In such a case, direction of the epipolar lines in right image doesn't depend anymore. All epipolar lines become parallel to vector \(\begin{bmatrix} \hat{E}_1 \\ \hat{E}_2 \end{bmatrix}\). A very special occurrence is once both epipoles are at infinity. This happens once a line containing \((C_1)\) and \((C_2)\), the baseline, is contained in both focal planes, or the retinal planes are parallel and horizontal in each image as in Fig. (4). The right pictures plot the epipolar lines corresponding to the point marked in the left pictures. This procedure is called rectification. If cameras share the same focal plane the common retinal plane is constrained to be parallel to the baseline and epipolar lines are parallel.

## 4. Neural net based Image-Based Visual Servo control (ANN-IBVS)

Over the last section we have focused more on single and double camera scenes, i.e. representing the robot arm visual sensory input. In this section, we shall focus on “Image-Based Visual Servo” (IBVS) which uses locations of object features on image planes (epipolar) for direct visual feedback. For instance, while reconsidering Fig. (1), it is desired to move a robotics arm in such a way that camera’s view changes from (an initial) to (final) view, and feature vector from \((q_0)\) to \((q_t)\). Here \((q_t)\) may comprise coordinates of vertices, or areas of the object to be tracked. Implicit in \((q_t)\) is the robot is normal to, and centered over features of an object, at a desired distance. Elements of the task are thus specified in image space. For a robotics system with an end-effector mounted camera, viewpoint and features are functions of relative pose of the camera to the target, (\(\xi_x^*\)). Such function is usually nonlinear and cross-coupled. A motion of end-effectors DOF results in complex motion of many features. For instance, a camera rotation can cause features to translate horizontally and vertically on the same image plane, as related via the following relationship :

\(\phi = f(\xi_x^*)\) (30)

Equation (30) is to be linearized. This is to be achieved around an operating point:

\(\delta\phi = {}^rJ_L(^c x^*)\delta^c x_t\) (31)

\( {}^rJ_L(^c x_t) = \left( \frac{\partial \phi}{\partial ^c x_t} \right) \) (32)

In Equation (32), \({}^rJ_L(^c x_t)\) is the Jacobian matrix, relating rate of change in robot arm pose to rate of change in feature space. Variously, this Jacobian is referred to as the feature Jacobian, image Jacobian, feature sensitivity matrix, or interaction matrix. Assume that the Jacobian is square and non-singular, then:

\( {}^c x_t = {}^rJ_L(^c x_t)^{-1} f \) (33)

from which a control law can be expressed by :

\( {}^c x_t = (K') {}^rJ_L(^c x_t)^{-1} (f_d - f(t)) \) (34)

will tend to move the robotics arm towards desired feature vector. In Equation (34), \(K'\) is a diagonal gain matrix, and (t) indicates a time varying quantity. Object posture rates \(\dot{x}_t\) are converted to robot end-effector rates. A Jacobian \({}^rJ_L(x_t)\) as derived from relative pose between the end-effector and camera, (\(x_t\)) is used for that purpose. In this respect, a technique to determine a transformation between a robot's end-effector and the camera frame is given by Lenz and Tsai, as (Lenz & Tsai, 1988). In a similar approach, end-effector rates may be converted to manipulator joint rates using the manipulator's Jacobian (Croke, 1994), as follows:

\(\dot{\theta}_t = {}^6J_a^t(\theta) {}^6\dot{x}_t\) (35)

\(\dot{\theta}_t\) represents the robot joint space rate. A complete closed loop equation can then be given by:

\(\dot{\theta}_t = K {}^6J_a^t(\theta) {}^6J_L{}^c x_t^{-1} (f_d - f(t))\) (36)

For achieving this task, an analytical expression of the error function is given by :

```
\(\phi = Z \Phi + \gamma (I_c - Z^T Z) \frac{\partial \delta_k}{\partial k}\) (37)
```

Here, \(\gamma \in \Re^n\) and \(Z^T\) is pseudo inverse of the matrix \(Z, Z \in \Re^{m \times n} = \Re(Z^T) = \Re(J_1^T)\) and J is the Jacobian matrix of task function as \(J = [\frac{\partial \delta}{\partial X}]\). Due to modeling errors, such a closed-loop system is relatively robust in a possible presence of image distortions and kinematics parameter variations of the Puma 560 kinematics. A number of researchers also have demonstrated good results in using this image-based approach for visual servoing. It is always reported that the significant problem is computing or estimating the feature Jacobian, where a variety of approaches have been used (Croke, 1994). The proposed IBVS structure of Weiss (Weiss et al., 1987 and Craig, 2004) controls robot joint angles directly using measured image features. Non-linearities include manipulator kinematics and dynamics as well as the perspective imaging model. Adaptive control was also proposed, since \(J_q^{-1}(\theta^*)\) is pose dependent. (Craig, 2004). In this study, changing relationship between robot posture and image feature change is learned during a motion via a learning neural system. The learning neural system accepts a weighted set of inputs (stimulus) and responds.

### 4.1 Visual mapping: Nonlinear function approximation ANN mapping

A layered feed-forward network consists of a certain number of layers, and each layer contains a certain number of units. There is an input layer, an output layer, and one or more hidden layers between the input and the output layer. Each unit receives its inputs directly from the previous layer (except for input units) and sends its output directly to units in the next layer. Unlike the Recurrent network, which contains feedback information, there are no connections from any of the units to the inputs of the previous layers nor to other units in the same layer, nor to units more than one layer ahead. Every unit only acts as an input to the immediate next layer. Obviously, this class of networks is easier to analyze theoretically than other general topologies because their outputs can be represented with explicit functions of the inputs and the weights.

In this research we focused on the use of Back-Propagation Algorithm as a learning method, where all associated mathematical formulae are in reference to Fig. (5). The figure depicts a multi-layer artificial neural net (a four layer) being connected to form the entire network which learns using the Back-propagation learning algorithm. To train the network and measure how well it performs, an objective function must be defined to provide an unambiguous numerical rating of system performance. Selection of the objective function is very important because the function represents the design goals and decides what training algorithm can be taken. For this research framework, a few basic cost functions have been investigated, where the sum of squares error function was used as defined by Equation (38):

```
\(E = \frac{1}{NP} \sum_{p=1}^{P} \sum_{n=1}^{N} (y_n - y_{pn})^2\) (38)
```

where p indexes the patterns in the training set, n indexes the output nodes, and \(y_n\) and \(y_{pn}\) are, respectively, the target hand joint space position and actual network output for the \(i^{th}\) output unit on the \(p^{th}\) pattern. An illustration of the layered network with an input layer, two hidden layers, and an output layer is shown in Fig. (5). In this network there are i
