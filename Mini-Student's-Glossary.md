Welcome to the cla-from-explainable-AI-to-causability-class-2019 wiki!


Mini Student’s Glossary:

Ante-hoc Explainability (AHE) := such models are interpretable by design, e.g. glass-box approaches; typical examples include linear regression, decision trees/lists, random forests, Naive Bayes and fuzzy inference systems; or GAMs, Stochastic AOGs, and deep symbolic networks; they have a long tradition and can be designed from expert knowledge or from data and are useful as framework for the interaction between human knowledge and hidden knowledge in the data.

argmax = argumentum maximi (or min = minimi) which delivers the local points of a function where the function values are a maximum ([(numpy.argmax)](https://docs.scipy.org/doc/numpy/reference/generated/numpy.argmax.html)).

BETA := Black Box Explanation through Transparent Approximation, developed by Lakkarju, Bach & Leskovec (2016) it learns two-level decision sets, where each rule explains the model behaviour.

Causability := the property concerning human intelligence (similarly to usability), whilst explainability is the property of an algorithm concerning artificial intelligence (see the paper here: [https://onlinelibrary.wiley.com/doi/full/10.1002/widm.1312](https://onlinelibrary.wiley.com/doi/full/10.1002/widm.1312))

Decomposition := process of resolving relationships into the consituent components (hopefully representing the relevant interest). Highly theoretical, because in real-world this is hard due to the complexity (e.g. noise) and untraceable imponderabilities on our observations.

Explainability := motivated by the opaqueness of so called “black-box” approaches it is the ability to provide an explanation on why a machine decision has been reached (e.g. why is it a cat what the deep network recognized). Finding an appropriate explanation is difficult, because this needs understanding the context and providing a description of causality and consequences of a given fact. (German: Erklärbarkeit; siehe auch: Verstehbarkeit, Nachvollziehbarkeit, Zurückverfolgbarkeit, Transparenz)

Explanation := set of statements to describe a given set of facts to clarify causality, context and consequences thereof and is a core topic of knowledge discovery involving “why” questionss (“Why is this a cat?”). (German: Erklärung, Begründung)

Explanatory power := is the ability of a set hypothesis to effectively explain the subject matter it pertains to (opposite: explanatory impotence).

European General Data Protection Regulation (EU GDPR) :=  Regulation EU 2016/679 – see the EUR-Lex 32016R0679 , will make black-box approaches difficult to use, because they often are not able to explain why a decision has been made (see explainable AI).

Gaussian Process (GP) := collection of stochastic variables indexed by time or space so that each of them constitute a multidimensional Gaussian distribution; provides a probabilistic approach to learning in kernel machines (See: Carl Edward Rasmussen & Christopher K.I. Williams 2006. Gaussian processes for machine learning, Cambridge (MA), MIT Press); this can be used for explanations. (see also: Visual Exploration Gaussian)

Gradient := a vector providing the direction of maximum rate of change.

Gradient explanation := for an input x is Egrad(x) = 
\begin{equation}
\frac{\partial h_k({x}) }{\partial {x}_{a,b}}
\end{equation}
The gradient quantifies how
much a change in each input-dimension would change the predictions S(x) within a small neighborhood
around the input.

The vector derivative of a scalar field f {\displaystyle f} f is called the gradient, and it can be represented as:

    grad ⁡ f = ∂ f ∂ x e → x + ∂ f ∂ y e → y + ∂ f ∂ z e → z = ∇ f {\displaystyle \operatorname {grad} f={\partial f \over \partial x}{\vec {e}}_{x}+{\partial f \over \partial y}{\vec {e}}_{y}+{\partial f \over \partial z}{\vec {e}}_{z}=\nabla f} \operatorname {grad}f={\partial f \over \partial x}{\vec e}_{x}+{\partial f \over \partial y}{\vec e}_{y}+{\partial f \over \partial z}{\vec e}_{z}=\nabla f

It always points in the direction of greatest increase of f {\displaystyle f} f, and it has a magnitude equal to the maximum rate of increase at the point—just like a standard derivative. In particular, if a hill is defined as a height function over a plane h ( x , y ) {\displaystyle h(x,y)} h(x,y), the gradient at a given location will be a vector in the xy-plane (visualizable as an arrow on a map) pointing along the steepest direction. The magnitude of the gradient is the value of this steepest slope.

In particular, this notation is powerful because the gradient product rule looks very similar to the 1d-derivative case:

    ∇ ( f g ) = f ∇ g + g ∇ f {\displaystyle \nabla (fg)=f\nabla g+g\nabla f} \nabla(f g) = f \nabla g + g \nabla f

However, the rules for dot products do not turn out to be simple, as illustrated by:

    ∇ ( u → ⋅ v → ) = ( u → ⋅ ∇ ) v → + ( v → ⋅ ∇ ) u → + u → × ( ∇ × v → ) + v → × ( ∇ × u → ) {\displaystyle \nabla ({\vec {u}}\cdot {\vec {v}})=({\vec {u}}\cdot \nabla ){\vec {v}}+({\vec {v}}\cdot \nabla ){\vec {u}}+{\vec {u}}\times (\nabla \times {\vec {v}})+{\vec {v}}\times (\nabla \times {\vec {u}})} \nabla (\vec u \cdot \vec v) = (\vec u \cdot \nabla) \vec v + (\vec v \cdot \nabla) \vec u + \vec u \times (\nabla \times \vec v) + \vec v \times (\nabla \times \vec u)

Ground truth := Ground truth is information provided by direct observation (empirical evidence) in contrast to information provided by inference.

Empirical evidence is information acquired by observation or by experimentation in order to verify the truth (accurate to reality) or to falsity (inaccurate to reality).  

In machine learning ground truth is defined as the accuracy of the training set's classification for supervised learning techniques. In standard statistics the ground truth is used to prove or disprove research hypotheses. "Ground truthing" refers to the process of collecting the proper objective (provable) data for this test.

Note: In medical informatics ground truth is called gold standard, which is a benchmark that is the best available under reproducible (!) conditions.

Personal Remark: In today's tensor-flow mentality students just fill large data sets in and they will always get a result, but often it is not argued whether and to what extent the results are reliable, reproducible, hence trustworthy. 

Interactive Machine Learning (iML) := machine learning algorithms which can interact with – partly human – agents and can optimize its learning behaviour trough this interaction. Holzinger, A. 2016. Interactive Machine Learning for Health Informatics: When do we need the human-in-the-loop? Brain Informatics (BRIN), 3, (2), 119-131.

Inverse Probability:= an older term for the probability distribution of an unobserved variable, and was described by De Morgan 1837, in reference to Laplace’s (1774) method of probability.

Kernel := class of algorithms for pattern analysis e.g. support vector machine (SVM); very useful for explainable AI

Kernel trick := transforming data into another dimension that has a clear dividing margin between the classes

L2-norm := a vector norm. It produces non-sparse coefficients. Sparsity refers to that only very few entries in a matrix (or vector) is non-zero. L1-norm has the property of producing many coefficients with zero values or very small values with few large coefficients. 

Logits Layer := the final layer in a neural network, which will return the raw values for predictions. 

Partial derivative o:= the derivative with respect to one vaiable and the others kept constant (as opposed to the total derivative, in which all variables are allowed to vary). 

Post-hoc Explainability (PHE) := such models are designed for interpreting black-box models and provide local explanations for a specific decision and re-enact on request, typical examples include LIME, BETA, LRP, or Local Gradient Explanation Vectors, prediction decomposition or simply feature selection.

Preference learning (PL) := concerns problems in learning to rank, i.e. learning a predictive preference model from observed preference information, e.g. with label ranking, instance ranking, or object ranking.  Fürnkranz, J., Hüllermeier, E., Cheng, W. & Park, S.-H. 2012. Preference-based reinforcement learning: a formal framework and a policy iteration algorithm. Machine Learning, 89, (1-2), 123-156.

Multi-Agent Systems (MAS) := include collections of several independent agents, could also be a mixture of computer agents and human agents. An exellent pointer of the later one is: Jennings, N. R., Moreau, L., Nicholson, D., Ramchurn, S. D., Roberts, S., Rodden, T. & Rogers, A. 2014. On human-agent collectives. Communications of the ACM, 80-88.

Transfer Learning (TL) := The ability of an algorithm to recognize and apply knowledge and skills learned in previous tasks to novel tasks or new domains, which share some commonality. Central question: Given a target task, how do we identify the commonality between the task and previous tasks, and transfer the knowledge from the previous tasks to the target one?
Pan, S. J. & Yang, Q. 2010. A Survey on Transfer Learning. IEEE Transactions on Knowledge and Data Engineering, 22, (10), 1345-1359, doi:10.1109/tkde.2009.191.

