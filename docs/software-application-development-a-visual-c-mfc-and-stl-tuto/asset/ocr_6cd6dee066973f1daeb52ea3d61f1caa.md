For \(\theta \in (4\pi/3, 2\pi]\), the law of sines allows one to determine the length of the side length \(c'\), i.e.,

\(\frac{\sin(E)}{h} = \frac{\sin(\pi/6)}{c'}\) (4.12a)

\(\Rightarrow c' = \frac{h}{2\sin(\theta - 7\pi/6)}\) (4.12b)

where the denominator is nonzero for \(\theta \in (4\pi/3, 2\pi]\). The local \(x\) and \(y\) components of the position of the port on the boundary of the block are \(x = c' \cos(\theta)\) and \(y = c' \sin(\theta)\), and hence, the global port position is

\(x_{\text{port}} = x_{\text{block}} + c' \cos(\theta)\) (4.13a)

\(y_{\text{port}} = y_{\text{block}} - c' \sin(\theta)\) (4.13b)

A similar analysis may be performed for a triangle block facing to the left rather than to the right (as pictured earlier). For the purpose of writing C++ code, the development that follows is divided into four angular domains: \(\theta \in [0, \pi/3]\), \(\theta \in (\pi/3, \pi]\), \(\theta \in [\pi, 5\pi/3)\), and \(\theta \in [5\pi/3, 2\pi]\).

For \(\theta \in [0, \pi/3]\), the \(x\) and \(y\) components of a port located on the boundary of the block are \(x = d\) and \(y = d \tan(\theta)\), and hence, the global port position is

\(x_{\text{port}} = x_{\text{block}} + d\) (4.14a)

\(y_{\text{port}} = y_{\text{block}} - d \tan(\theta)\) (4.14b)

For \(\theta \in (\pi/3, \pi]\), the law of sines allows one to determine the length of the side length \(c\), i.e.,

\(\frac{\sin(B)}{h} = \frac{\sin(\pi/6)}{c}\) (4.15a)

\(\Rightarrow c = \frac{h}{2\sin(\theta - \pi/6)}\) (4.15b)

where the denominator is nonzero for \(\theta \in (\pi/3, \pi]\). The \(x\) and \(y\) components, with respect to the local triangle coordinate system, of the position of the port on the boundary of the block are \(x = c \cos(\theta)\) and \(y = c \sin(\theta)\), and hence, the global port position is

\(x_{\text{port}} = x_{\text{block}} + c \cos(\theta)\) (4.16a)

\(y_{\text{port}} = y_{\text{block}} - c \sin(\theta)\) (4.16b)

For \(\theta \in [\pi, 5\pi/3)\), the law of sines allows one to determine the length of the side length \(c'\), i.e.,

\(\frac{\sin(E)}{h} = \frac{\sin(\pi/6)}{c'}\) (4.17a)

\(\Rightarrow c' = \frac{h}{2\sin(11\pi/6 - \theta)}\) (4.17b)