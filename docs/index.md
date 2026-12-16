---
highlights:
  - title: "A graph over the disease classes"
    text: "Each class becomes a node, linked to the classes it most resembles. The model reasons explicitly about the categories it is most likely to confuse, rather than hoping a single classifier separates them."
  - title: "Quantum-enhanced node features"
    text: "A compact 5-qubit variational circuit maps the relations between classes into a Hilbert space. Its measurements are added to every class feature, capturing higher-order correlations that make each class more compact."
  - title: "Prototypes with their own spread"
    text: "Every class learns a prototype and its own variance, so a visually diverse class can keep a wide boundary while a uniform one stays tight. A center loss pulls each embedding toward its prototype."
  - title: "More than extra parameters"
    text: "With everything else fixed, the 225-parameter quantum layer beats a classical layer with the same number of parameters and a larger one with 375."

stats:
  - value: "83.80%"
    label: "accuracy on GastroVision"
    note: "22 classes · best prior 82.35%"
  - value: "92.39%"
    label: "accuracy on GastroEndoNet"
    note: "+5.39 over the best prior work"
  - value: "99.37%"
    label: "accuracy on Kvasir-Capsule"
    note: "best prior 98.66%"
  - value: "97.28%"
    label: "cross-dataset accuracy"
    note: "trained on Hyper-Kvasir, tested on GastroVision"
---

## Abstract {#overview}

Early diagnosis of gastrointestinal (GI) diseases is essential for treatment
quality, patient outcomes and survival, and automated diagnosis from endoscopic
images is increasingly important. Yet existing deep learning methods struggle
with two problems at once: different diseases often look alike (inter-class
similarity), and one disease can look very different from image to image
(intra-class variance). We propose a hybrid quantum-classical graph framework
with prototypical learning that addresses both. Quantum-enhanced node features
make classical representations more expressive and reduce intra-class variance,
and a graph over the disease classes models how they relate, so visually
similar categories can be told apart. A Gaussian prototypical network provides
an interpretable final decision. On GastroVision, GastroEndoNet and
Kvasir-Capsule the model consistently surpasses the state of the art.

{% include stats.html %}

## Contributions {#contributions}

{% include highlights.html %}

## Method {#method}

The model turns each endoscopic image into one feature per disease class, and
reasons over those class features as a graph. Features from three pre-trained
backbones at several depths are fused into class-specific nodes $$p_{k,c}$$.
Classes that look alike are connected by edges, and a hybrid quantum-classical
gated graph network updates every node from its neighbours. Each updated node is
then scored against a learned Gaussian prototype for its class, and the most
likely class is the prediction.

The two halves of the problem are handled by different parts of the model. The
class graph targets inter-class similarity: it makes the network compare the
categories it is most likely to confuse. The quantum features and the prototype
loss target intra-class variance: they pull every image of a class toward one
compact region of the embedding space.

#{% include figure.html
 #  src="figures/overview.jpg"
 #  alt="Framework overview. (a) An endoscopy image passes through ResNet-50, Inception-V3 and ViT to give stacked feature vectors. (b) The features become nodes of an inter-class similarity graph. (c) Each node feature #is extended with a quantum feature embedding. (d) After a GCN, class prototypes are learned, shown as a t-SNE plot of clusters with prototype markers."
#   caption="**Overview.** (a) Multi-modal, multi-resolution feature extraction. (b) Inter-class similarity graph. (c) Quantum-enhanced node features. (d) Prototype-based classification."
#   width="text" %}

### Multi-resolution, multi-modal features {#features}

Different CNNs pick up different fine-grained patterns, and a Vision Transformer
adds global context. We take features from ResNet-50 (conv2_x, conv4_x and the
final pooling layer), Inception-V3 (Mixed_6e and the final pooling layer) and
ViT-L/16 (the 16th and final encoder layers), and arrange them as eight
1024-dimensional views $$y_k^v$$ of the same image. A learnable projection $$g_c$$
per class is applied to every view and averaged, which keeps the evidence that
is consistent across views and dampens view-specific noise.

$$
p_{k,c} = \frac{1}{a_0} \sum_{v=1}^{a_0} g_c\left(y_k^v\right), \qquad a_0 = 8
$$

### Inter-class similarity graph {#graph}

Classes are connected according to the cosine similarity of their features.
Instead of a fixed threshold, the rule is relative: each class links to the
$$m = 2$$ classes most similar to it, and an edge is kept if either class
chooses the other. The graph is then refined end-to-end by the classification
task, so its connections adapt to whatever best separates the classes.

$$
A_{i,j} =
\begin{cases}
1, & \text{if } j \in \mathcal{N}_m(i) \text{ or } i \in \mathcal{N}_m(j) \\
0, & \text{otherwise}
\end{cases}
$$

### Quantum-enhanced node features {#quantum}

Two rounds of cross-attention describe each pair of classes: each class first
attends to the global image representation, then the two classes attend to each
other. A fully connected layer turns this into a relation vector
$$R_{i,j}$$ with one entry per qubit. The vector is angle-encoded into a
parameterised circuit of $$N_q = 5$$ qubits with trainable rotations and
entangling layers, and every qubit is measured with Pauli-Z.

$$
\lvert \psi_{i,j}(\theta) \rangle = U(\theta)\, F^{AE}(R_{i,j})\, \lvert 0 \rangle^{\otimes N_q},
\qquad
z_{i,j}^{(q)} = \langle \psi_{i,j}(\theta) \rvert\, Z_q \,\lvert \psi_{i,j}(\theta) \rangle
$$

The node features are encoded the same way into two further quantum
embeddings, $$U^q_i$$ and $$V^q_i$$. A gated GCN layer aggregates these quantum
messages from each node's neighbours and concatenates the result onto the
classical feature. Two such layers each add five quantum dimensions, giving
522-dimensional nodes, and the circuit stays small enough for today's
noisy intermediate-scale quantum (NISQ) hardware.

### Gaussian prototype classifier {#prototypes}

Each class learns a prototype $$P_{\text{proto},c}$$ rather than using a class
mean, together with its own inverse covariance
$$\sigma^{-1} = 1 + \mathrm{softplus}(\sigma^{\text{raw}})$$. A class node is
scored by the Gaussian log-likelihood $$-\tfrac{1}{2} D_{k,c}^2$$ of its
Mahalanobis distance to the prototype. Training adds a center loss, the
distance between each node and its prototype, which makes every class more
compact.

$$
\begin{gathered}
D_{k,c} = \sqrt{\left(P_{k,c} - P_{\text{proto},c}\right)^{\top} \sigma^{-1} \left(P_{k,c} - P_{\text{proto},c}\right)} \\
\mathcal{L}_{total} = \mathcal{L}_{CE} + \epsilon\, \mathcal{L}_{center}, \qquad \epsilon = 0.41
\end{gathered}
$$

## Results {#results}

We evaluate on three public benchmarks: GastroVision (22 classes), GastroEndoNet
(4 classes) and Kvasir-Capsule (11 classes), using the official or standard
splits. Metrics are macro-averaged, so every class counts equally on these
imbalanced datasets. We compare only against work that follows the same
protocol. The model is best on every metric on all three datasets, reaching
**83.80% accuracy on GastroVision**, **92.39% on GastroEndoNet** (5.39 points
above the best prior work) and **99.37% on Kvasir-Capsule**. For scale, it has
about 353M parameters and needs 71.62 GFLOPs per image, close to ViT-L/16 alone.

### Comparison with the state of the art {#sota}

<table>
  <thead>
    <tr>
      <th>Dataset</th>
      <th>Method</th>
      <th style="text-align:right">Accuracy ↑</th>
      <th style="text-align:right">F1 ↑</th>
      <th style="text-align:right">Precision ↑</th>
      <th style="text-align:right">Recall ↑</th>
      <th style="text-align:right">MCC ↑</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GastroVision</td><td>EfficientNet-B0</td><td style="text-align:right">67.02</td><td style="text-align:right">42.76</td><td style="text-align:right">49.43</td><td style="text-align:right">41.54</td><td style="text-align:right">62.91</td></tr>
    <tr><td></td><td>DenseNet-169</td><td style="text-align:right">69.55</td><td style="text-align:right">47.38</td><td style="text-align:right">60.20</td><td style="text-align:right">44.61</td><td style="text-align:right">65.70</td></tr>
    <tr><td></td><td>DenseNet-121</td><td style="text-align:right">82.35</td><td style="text-align:right">64.67</td><td style="text-align:right">72.15</td><td style="text-align:right">62.13</td><td style="text-align:right">80.22</td></tr>
    <tr><td></td><td>Fahad et al.</td><td style="text-align:right">—</td><td style="text-align:right">66.60</td><td style="text-align:right">76.20</td><td style="text-align:right">63.90</td><td style="text-align:right">80.90</td></tr>
    <tr class="t-ours"><td></td><td><strong>Ours</strong></td><td style="text-align:right"><strong>83.80</strong></td><td style="text-align:right"><strong>68.17</strong></td><td style="text-align:right"><strong>77.49</strong></td><td style="text-align:right"><strong>65.12</strong></td><td style="text-align:right"><strong>81.83</strong></td></tr>
    <tr class="t-sep"><td>GastroEndoNet</td><td>Bisht et al.</td><td style="text-align:right">77.51</td><td style="text-align:right">76.71</td><td style="text-align:right">78.74</td><td style="text-align:right">76.10</td><td style="text-align:right">—</td></tr>
    <tr><td></td><td>Masum et al.</td><td style="text-align:right">87.00</td><td style="text-align:right">87.75</td><td style="text-align:right">87.00</td><td style="text-align:right">88.25</td><td style="text-align:right">—</td></tr>
    <tr><td></td><td>Abbas et al.</td><td style="text-align:right">—</td><td style="text-align:right">75.00</td><td style="text-align:right">76.00</td><td style="text-align:right">75.00</td><td style="text-align:right">—</td></tr>
    <tr><td></td><td>Masum et al.</td><td style="text-align:right">87.00</td><td style="text-align:right">86.50</td><td style="text-align:right">86.25</td><td style="text-align:right">87.00</td><td style="text-align:right">—</td></tr>
    <tr class="t-ours"><td></td><td><strong>Ours</strong></td><td style="text-align:right"><strong>92.39</strong></td><td style="text-align:right"><strong>92.20</strong></td><td style="text-align:right"><strong>92.35</strong></td><td style="text-align:right"><strong>92.10</strong></td><td style="text-align:right"><strong>89.80</strong></td></tr>
    <tr class="t-sep"><td>Kvasir-Capsule</td><td>EfficientNet-B0</td><td style="text-align:right">82.71</td><td style="text-align:right">79.44</td><td style="text-align:right">83.82</td><td style="text-align:right">76.77</td><td style="text-align:right">79.28</td></tr>
    <tr><td></td><td>DenseNet-169</td><td style="text-align:right">85.36</td><td style="text-align:right">81.92</td><td style="text-align:right">85.87</td><td style="text-align:right">79.37</td><td style="text-align:right">82.48</td></tr>
    <tr><td></td><td>DenseNet-121</td><td style="text-align:right">82.00</td><td style="text-align:right">63.74</td><td style="text-align:right">69.13</td><td style="text-align:right">61.95</td><td style="text-align:right">80.09</td></tr>
    <tr><td></td><td>Mei et al.</td><td style="text-align:right">98.66</td><td style="text-align:right">98.66</td><td style="text-align:right">98.68</td><td style="text-align:right">98.66</td><td style="text-align:right">—</td></tr>
    <tr class="t-ours"><td></td><td><strong>Ours</strong></td><td style="text-align:right"><strong>99.37</strong></td><td style="text-align:right"><strong>99.23</strong></td><td style="text-align:right"><strong>99.47</strong></td><td style="text-align:right"><strong>98.99</strong></td><td style="text-align:right"><strong>99.25</strong></td></tr>
  </tbody>
</table>

**Table 1.** Comparison with prior work, in %. Bold marks the best result per
dataset. The two Masum et al. rows are separate 2025 papers.
{: .caption}

### Generalisation across datasets {#cross}

To test robustness under distribution shift, we train on the six classes that
Hyper-Kvasir shares with GastroVision and test on GastroVision.

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th style="text-align:right">Accuracy ↑</th>
      <th style="text-align:right">F1 ↑</th>
      <th style="text-align:right">Precision ↑</th>
      <th style="text-align:right">Recall ↑</th>
      <th style="text-align:right">MCC ↑</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>DenseNet-121</td><td style="text-align:right">96.23</td><td style="text-align:right">96.00</td><td style="text-align:right">95.00</td><td style="text-align:right">96.00</td><td style="text-align:right">95.15</td></tr>
    <tr><td>DenseNet-169</td><td style="text-align:right">80.98</td><td style="text-align:right">76.39</td><td style="text-align:right">79.50</td><td style="text-align:right">75.44</td><td style="text-align:right">75.38</td></tr>
    <tr class="t-ours"><td><strong>Ours</strong></td><td style="text-align:right"><strong>97.28</strong></td><td style="text-align:right"><strong>96.74</strong></td><td style="text-align:right"><strong>96.70</strong></td><td style="text-align:right"><strong>96.87</strong></td><td style="text-align:right"><strong>96.40</strong></td></tr>
  </tbody>
</table>

**Table 2.** Cross-dataset results, in %: trained on Hyper-Kvasir, tested on
GastroVision.
{: .caption}

{% include figure.html
   src="figures/tsne_kvasir.jpg"
   alt="Two t-SNE plots of the Kvasir-Capsule embeddings. Left, at the first epoch: points from eleven classes are widely scattered and overlap, and the prototype markers sit away from clear clusters. Right, at the best epoch: each class forms a compact, well-separated cluster with its prototype at the centre."
   caption="**Classes become compact clusters around their prototypes.** t-SNE of the node embeddings on Kvasir-Capsule at the first epoch (left) and the best epoch (right). Light circles are training samples, dark triangles test samples, and crosses the learned prototypes."
   width="wide" %}

## Ablations {#ablations}

All ablations run on GastroVision, the hardest of the three datasets. They test
the two graph modules, the quantum layer against a classical replacement, the
prototype scoring rule and the center loss. Representative variants:

<table>
  <thead>
    <tr>
      <th>Variant</th>
      <th style="text-align:right">Accuracy ↑</th>
      <th style="text-align:right">F1 ↑</th>
      <th style="text-align:right">Precision ↑</th>
      <th style="text-align:right">Recall ↑</th>
      <th style="text-align:right">MCC ↑</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Class graph only (no quantum features)</td><td style="text-align:right">81.40</td><td style="text-align:right">65.82</td><td style="text-align:right">68.24</td><td style="text-align:right">64.47</td><td style="text-align:right">79.17</td></tr>
    <tr><td>Quantum features only (no class graph)</td><td style="text-align:right">82.66</td><td style="text-align:right"><strong>70.79</strong></td><td style="text-align:right">72.58</td><td style="text-align:right">70.02</td><td style="text-align:right">80.62</td></tr>
    <tr><td>Classical MLP instead of quantum layer, 375 params</td><td style="text-align:right">82.41</td><td style="text-align:right">65.58</td><td style="text-align:right">75.83</td><td style="text-align:right">62.75</td><td style="text-align:right">80.29</td></tr>
    <tr><td>Classical MLP instead of quantum layer, 225 params</td><td style="text-align:right">83.10</td><td style="text-align:right">66.84</td><td style="text-align:right">76.40</td><td style="text-align:right">64.34</td><td style="text-align:right">81.07</td></tr>
    <tr><td>Euclidean prototypes</td><td style="text-align:right">82.47</td><td style="text-align:right">64.63</td><td style="text-align:right">71.05</td><td style="text-align:right">61.98</td><td style="text-align:right">80.35</td></tr>
    <tr><td>Cosine prototypes</td><td style="text-align:right">82.03</td><td style="text-align:right">70.32</td><td style="text-align:right">71.39</td><td style="text-align:right"><strong>70.15</strong></td><td style="text-align:right">79.95</td></tr>
    <tr><td>No center loss</td><td style="text-align:right">81.53</td><td style="text-align:right">66.52</td><td style="text-align:right">71.00</td><td style="text-align:right">64.53</td><td style="text-align:right">79.31</td></tr>
    <tr class="t-ours"><td><strong>Full model</strong></td><td style="text-align:right"><strong>83.80</strong></td><td style="text-align:right">68.17</td><td style="text-align:right"><strong>77.49</strong></td><td style="text-align:right">65.12</td><td style="text-align:right"><strong>81.83</strong></td></tr>
  </tbody>
</table>

**Table 3.** Representative ablation variants on GastroVision, in %. Bold marks
the best result per column.
{: .caption}

Every component contributes. Removing either the class graph or the quantum
features costs accuracy, so it pays to model inter-class similarity and
intra-class variance together. Swapping the quantum layer for a classical MLP
with exactly the same 225 parameters lowers accuracy by 0.70 points and F1 by
1.33. A larger MLP with 375 parameters does worse still, so the gain does not
come from extra capacity. Learning a variance for each class beats both
Euclidean and cosine scoring on accuracy, precision and MCC. The center loss
adds 2.27 points of accuracy and 6.49 of precision. The paper reports every
variant.
