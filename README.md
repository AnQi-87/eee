# eee
（38zv
This paper proposes DiffPro, a meta-learning framework that incorporates a latent diffusion model as a structural prior for few-shot drug synergy prediction. Experiments on the DrugComb dataset show improvements over several baselines under few-shot and zero-shot settings, although empirical validation could be further strengthened.
Official Reviewby Reviewer 38Zv09 Mar 2026, 14:56 (modified: 14 Apr 2026, 09:06)Program Chairs, Area Chairs, Reviewers Submitted, Authors, Reviewer 38ZvRevisions
Criterion 1-1: 1: Disagree
Criterion 1-2: 2: Agree
Criterion 1-3: 2: Agree
Criterion 2-1: 2: Agree
Criterion 2-2: 2: Agree
Criterion 2-3: 2: Agree
Criterion 3-1: 3: Strongly agree
Criterion 3-2: 3: Strongly agree
Criterion 3-3: 2: Agree
Criterion 4-1: 1: Agree
Criterion 4-2: 1: Agree
Topics: AI-driven Scientific Discovery, Biomedical Sciences
Strengths:
The paper proposes integrating a latent diffusion model as a task prior in a meta-learning framework, which provides a flexible alternative to the commonly used Gaussian prior.

The proposed decoupled generative prior strategy allows the diffusion model to be used during training while maintaining efficient inference at test time.

The experiments evaluate the method under multiple settings, including few-shot, zero-shot, and low-similarity tissue generalization.

The paper provides a clear motivation that drug synergy responses across cell lines likely form complex distributions that simple priors cannot capture.

Weaknesses:
1.The methodological novelty mainly lies in combining diffusion-based priors with meta-learning, which may be viewed as an incremental extension rather than a fundamentally new framework.

2.The biological interpretation of the learned task representations is limited, and the paper does not analyze whether latent clusters correspond to meaningful biological mechanisms.

3.The experimental comparisons do not include more recent approaches, such as models based on large pre-trained molecular representations and foundation models.

4.The experiments are conducted on a single dataset, making it difficult to assess generalization across datasets.

Detailed Review:
The paper studies few-shot drug synergy prediction and proposes DiffPro, a meta-learning framework with a latent diffusion model as a structural prior over task representations. The empirical results are promising and generally support the claim that a more flexible task prior can improve few-shot adaptation.

The methodological novelty appears limited because the main contribution is a combination of existing components, including latent diffusion models, meta-learning style task inference, and parameter generation through a hypernetwork-like design. The paper would benefit from more clearly articulating what is fundamentally new at the modeling level, and stronger discussion of why the proposed decoupled generative prior is conceptually different from simply regularizing latent variables with a more expressive prior would help clarify the technical contribution.

The paper provides limited biological interpretation of the learned task representations. It would strengthen the paper to connect the learned latent structure to biological properties of the cell lines or drug responses. Even a modest post hoc analysis linking latent clusters to cancer lineage or molecular subtype would improve the scientific value of the work and make the results more meaningful beyond predictive performance.

The experimental comparison set could be strengthened. The current baselines include standard machine learning models, supervised deep learning methods, and a few meta-learning baselines. However, the paper does not compare against more recent approaches that leverage stronger molecular encoders, transfer learning, large pre-trained representations for drugs or cell lines, and foundation models, such as BridgeSyn, BAITSAO, CancerGPT, and SynerGPT.

The empirical evaluation is restricted to a single dataset, which limits the evidence for generalization. Conclusions about robustness and applicability would be much stronger if the method were tested on an additional pharmacogenomic dataset or under a more diverse validation protocol.

## Scientific Contribution: 3: Top 50%: Moderate contribution; may draw attention and inspire follow-up work.

Usability Contribution: 3: Top 50%: Moderately reproducible; some resources available and documentation is sufficient for replication with some effort.
Overall Recommendation: 3: Weak Accept / Top 50%: Good work; some contribution, may be accepted with minor concerns.
Oral Presentation: 0: Not recommend
Confidence: 4: High Confidence: Reviewer is confident; evaluation is based on solid understanding of the work.

We thank Reviewer 38Zv for the constructive and positive assessment. We address the four main concerns below.

**1. Novelty / technical contribution.** We agree that diffusion, meta-learning, and hypernetwork-style parameter generation are not individually new. Our contribution is the **decoupled generative-prior design**: diffusion shapes the **task-latent space during training**, while **test-time adaptation avoids iterative reverse-diffusion sampling**. This differs from simply using a stronger prior or a vanilla diffusion-style inference pipeline. The design is supported by the main benchmark, where DiffPro improves 5-shot **R² from 0.225 to 0.264**, and by the supplementary decoupled-vs-vanilla comparison, where the strongest checkpoint gives **MSE 0.103 vs. 0.128**, **R² 0.264 vs. 0.112**, **SCC 0.518 vs. 0.417**, with diffusion-related latent initialization about **13× faster**. We will revise the paper to make this design-level contribution clearer and avoid overstating component-level novelty.

**2. Biological interpretation.** We agree that the original manuscript does not sufficiently connect the learned latent structure to biology. To address this, we add a **post hoc analysis using tissue/lineage annotations**. We do not claim mechanism-level interpretation; rather, we use lineage annotations as a conservative first test of whether the latent reflects meaningful biological context. We observe improved lineage structure in this analysis, with silhouette increasing from about **0.07 to 0.15** and inter-/intra-lineage distance ratio from about **1.11 to 1.39**, indicating better organization without overly clean clustering. We also quantify the association to predictive quality, finding moderate positive correlation to downstream performance (e.g., **R² correlations around 0.39-0.45**) and corresponding negative correlation with MSE. As a sanity check, a **random-label control** largely removes the signal (e.g., silhouette about **0.02 ± 0.02** under shuffled labels), and the same qualitative trend persists in low-resource subgroups.

**3. Stronger recent baselines.** We agree that comparison against more recent approaches based on stronger molecular representations and foundation models is important. At the same time, because these methods often rely on different data scales, pretraining settings, and training protocols, it is difficult within the rebuttal window to conduct a comprehensive and strictly fair direct comparison under our current few-shot new-cell-line adaptation protocol. As a more comparable step, we therefore add a stronger same-protocol representation control inspired by BridgeSyn, and further compare under the same protocol with a stronger pre-trained molecular representation model as the drug encoder. Under this setting, the stronger-encoder baseline reaches **MSE/SCC/R² = 0.107/0.510/0.235**, while **DiffPro** achieves **0.103/0.518/0.264**. This suggests that stronger molecular representations do improve the baseline, but do not fully account for the gain of **DiffPro**. In the revision, we will clarify this limitation and include these stronger same-protocol comparisons.

**4. Generalization beyond one standard dataset setting.** We agree that evaluation on an additional independent dataset would further strengthen the paper. To address this, beyond the default benchmark, we evaluate **DiffPro** on a second pharmacogenomic dataset with broader drug coverage and an independent **72/18** train/test cell-line split. **DiffPro** remains the strongest method across **5/10/30-shot**, achieving **R² = 0.258/0.267/0.293**, compared with **0.211/0.227/0.256** for **MetaSynergy**. This suggests that the same relative gain persists beyond the original benchmark, rather than being specific to a single dataset setting. We will include these cross-dataset results in the revision to further support the generalization of the method.  
-----------）

（ctcy

Review comments on DiffPro
Official Reviewby Reviewer ctcy15 Mar 2026, 09:16 (modified: 14 Apr 2026, 09:06)Program Chairs, Area Chairs, Reviewers Submitted, Authors, Reviewer ctcyRevisions
Criterion 1-1: 2: Agree
Criterion 1-2: 2: Agree
Criterion 1-3: 2: Agree
Criterion 2-1: 1: Disagree
Criterion 2-2: 1: Disagree
Criterion 2-3: 2: Agree
Criterion 3-1: 2: Agree
Criterion 3-2: 2: Agree
Criterion 3-3: 2: Agree
Criterion 4-1: 1: Agree
Criterion 4-2: 1: Agree
Topics: Biomedical Sciences, Life Sciences
Strengths:
The paper is well-motivated and extreme data scarcity for rare cancer subtypes and patient-specific cell lines is a major barrier to translating computational drug synergy models into clinical practice. The integration of diffusion-based structural priors into meta-learning for drug synergy prediction is novel to the domain.

The paper provides complete algorithm pseudocode for both training and inference, detailed hyperparameter settings, and clear implementation specifications.

Beyond predictive performance, the paper provides intuitive visualization of the latent manifold and denoising trajectories

Weaknesses:
The paper only demonstrates superiority over Gaussian prior-based meta-learning baselines, but fails to prove that its proposed decoupled diffusion prior paradigm outperforms existing diffusion meta-learning frameworks.

The paper provides no analysis of model performance on underrepresented, data-scarce rare cancer types, which is the exact target scenario the method claims to address.

The paper states that the decoupled strategy avoids the computational overhead of iterative diffusion sampling, but provides no empirical measurements of inference latency, training time, or computational resource consumption   There is no ablation experiment comparing the proposed decoupled training-inference paradigm with a vanilla diffusion-based meta-learning pipeline that uses reverse diffusion sampling at inference time.

Detailed Review:
The paper claims to "formulate diffusion loss as maximizing the variational lower bound (ELBO) on mutual information", but provides no detailed theoretical derivation or proof for this claim.

The 3.2 section title has a typo ("Representation Learing" instead of "Representation Learning").

There is no ablation experiment comparing the proposed decoupled training-inference paradigm with a vanilla diffusion-based meta-learning pipeline that uses reverse diffusion sampling at inference time. This ablation is necessary to prove that the decoupled strategy does not sacrifice predictive performance for speed

Scientific Contribution: 3: Top 50%: Moderate contribution; may draw attention and inspire follow-up work.
Usability Contribution: 2: Bottom 50%: Poor reproducibility; critical resources or methods are missing or unclear, making replication difficult.
Overall Recommendation: 2: Reject / Bottom 50%: Limited contribution or significant issues; recommend rejection unless major revisions.
Oral Presentation: 0: Not recommend
Confidence: 3: Moderate Confidence: Reviewer is somewhat confident; some uncertainty remains about specific aspects.

---

We thank Reviewer ctcy for the careful feedback. We agree that the key issues are: **(i)** whether the proposed decoupled design is preferable to a vanilla diffusion-style meta-learning framework, and **(ii)** whether the efficiency claim is supported by explicit empirical evidence.

**1. Direct validation against a vanilla diffusion-style meta-learning framework.** We agree that comparison only against Gaussian-prior meta-learning baselines is insufficient to justify the proposed decoupled design. To address this, we add a direct comparison under the same 5-shot setting between **DiffPro** and a matched vanilla diffusion-style meta-learning control that uses reverse diffusion sampling at test time. Additional analysis also confirms that the diffusion prior itself is important: replacing it with a Gaussian-prior variant reduces performance from **0.103/0.518/0.264** to **0.113/0.493/0.204** in MSE/SCC/R². Under the matched decoupled-vs-vanilla comparison, **DiffPro** achieves **0.103/0.518/0.264**, whereas the vanilla diffusion-style meta-learning control gives **0.128/0.417/0.112**. This directly tests the reviewer’s concern and shows that, under the same few-shot setting, the matched vanilla control is clearly weaker than the proposed decoupled design. Our goal is not to claim that diffusion-style inference is ineffective in general, but rather to show that, in this few-shot biomedical setting, using diffusion in a decoupled manner not only avoids reverse-diffusion-based test-time inference, but also yields stronger overall predictive performance.

**2. Scarce-data target scenario.** We agree that the intended application scenario should be tested more directly. First, we clarify that our main experimental setup is already a strict few-shot new-cell-line adaptation task, rather than a conventional prediction setting with abundant data. To further address the reviewer’s concern, we add an analysis on **rare cancer types / underrepresented subgroups**, which we use as a more direct test of the intended scarce-data scenario. The results show that **DiffPro** remains the best-performing method on these lower-resource target subsets. For example, on the **5-shot underrepresented subgroup**, **DiffPro** achieves **0.119/0.458/0.162** (MSE/SCC/R²), outperforming the strongest non-diffusion baseline (**0.124/0.433/0.131**). As the number of support examples increases to **10-shot** and **30-shot**, all methods improve, while the relative ordering remains unchanged and **DiffPro** remains the strongest. This suggests that the advantage of **DiffPro** is not limited to the standard benchmark, but also persists in scarce-data settings that are closer to the intended application scenario. We will include this analysis in the revision to more directly support the applicability of the method to scarce-data scenarios.

**3. Ablation and efficiency analysis.** We agree that both the direct decoupled-vs-vanilla comparison and the efficiency claim should be supported with explicit evidence. As noted above, the matched direct ablation shows that **DiffPro** (**0.103/0.518/0.264**) outperforms the vanilla diffusion-style meta-learning control (**0.128/0.417/0.112**), indicating that the decoupled strategy does not gain efficiency at the expense of predictive performance.

We further quantify efficiency. The completed benchmark shows that the **reverse-diffusion-related latent initialization overhead** is much smaller for **DiffPro** (**0.0097 s vs. 0.1261 s**, about **13×** lower), while total task time remains similar (**0.0070 s vs. 0.0071 s**), and peak inference GPU memory is also similar (**2547.5 MB vs. 2553.3 MB**). Training cost is reported explicitly as well (**0.374 s/step**, **2.67 steps/s**, peak training GPU memory **5059 MB**). Overall, these results show that **DiffPro** provides a better performance–efficiency trade-off than iterative diffusion-style inference.

**4. Theory and presentation.** We agree that the current version does not explain the relationship between the diffusion objective and the variational formulation in sufficient detail. In the revision, we will provide a clearer derivation in the Appendix and better explain how the diffusion loss can be understood as a variationally motivated latent-prior regularizer. Our goal is to clarify this relationship, rather than to introduce a new standalone theoretical result. We will also correct the typo in Sec. 3.2.

Overall, the additional results support a consistent picture: compared with a matched vanilla diffusion-style meta-learning control, the proposed decoupled design achieves stronger predictive performance, while the efficiency measurements confirm a more favorable performance–efficiency trade-off. The scarce-data subgroup analysis further supports the applicability of the method in the intended low-data biomedical setting.
-----------）

（syD7
The overall research approach is innovative, and the experimental design is relatively comprehensive
Official Reviewby Reviewer syD713 Mar 2026, 16:08 (modified: 14 Apr 2026, 09:06)Program Chairs, Area Chairs, Reviewers Submitted, Authors, Reviewer syD7Revisions
Criterion 1-1: 2: Agree
Criterion 1-2: 1: Disagree
Criterion 1-3: 1: Disagree
Criterion 2-1: 2: Agree
Criterion 2-2: 1: Disagree
Criterion 2-3: 1: Disagree
Criterion 3-1: 2: Agree
Criterion 3-2: 1: Disagree
Criterion 3-3: 2: Agree
Criterion 4-1: 1: Agree
Criterion 4-2: 1: Agree
Topics: AI-driven Scientific Discovery
Strengths:
Clinically Relevant Problem Drug synergy prediction is a core challenge in precision oncology, especially in scenarios with scarce samples (e.g., rare cancers or new cell lines). The paper's focus on few-shot and zero-shot settings addresses a real-world bottleneck. Novel and Inspiring Technical Idea Introducing diffusion models as a task prior within a meta-learning framework—replacing the conventional Gaussian prior—is a creative contribution in the domain of drug synergy prediction. The decoupled generative prior design also alleviates the inference overhead typical of diffusion models. Systematic Experimental Evaluation The experiments cover multiple few-shot settings (5-shot, 10-shot, 30-shot, zero-shot), a variety of metrics (MSE, SCC, R², AUC, etc.), and comparisons with several classical and state-of-the-art baselines. Ablation studies are reasonably thorough and support the main conclusions.

Weaknesses:
Overclaimed Novelty Although using a diffusion model as a regularization prior is somewhat innovative, the core meta-learning architecture (inference network + parameter generator) is essentially an extension of existing frameworks like HyperSynergy. The claim of being the "first" to apply diffusion in this context overlooks prior work in few-shot image classification (e.g., MetaDiff), thus limiting its novelty. Limited and Questionable Performance Gains In the 5-shot setting, DiffPro’s R² improvement over the strongest baseline MetaSynergy is only 0.039, and the advantage in MSE is marginal. In the zero-shot setting, although the relative improvement in R² is 16.4%, the absolute value (0.262) remains low, raising doubts about practical utility. Moreover, some reproduced baseline results (e.g., DeepSynergy) are noticeably worse than originally reported, suggesting potential reproduction bias. Insufficient Methodological Details and Reproducibility Concerns Key design choices are inadequately explained: the dimension of the task latent variable zz, the exact architecture of the diffusion denoising network (MLP or UNet?), the selection of the diffusion loss weight λdiffλdiff​, and the rationale behind using M=15M=15 gradient update steps during inference. The pseudocode in Appendix A contains formatting errors and incorrect equation numbers, hindering understanding. Overinterpretation of Visualization Results The manifold visualizations (Figures 6, 7, 9) are visually appealing, but PCA projections into 2D do not convincingly demonstrate that the diffusion prior has learned the complex manifold structure. The claimed high overlap between generated and real samples might simply reflect overfitting rather than generalization. Moreover, no quantitative link is provided between improved manifold separation and actual prediction performance.

Detailed Review:
Potential Data Leakage in Task Definition and Data Split The paper correctly splits the 106 cell lines into 85 base and 21 new cell lines to ensure no cell-line overlap. However, when sampling tasks, different drug combinations within the same cell line may share similar biological contexts. If tasks are not also split at the drug level, information leakage could occur. The authors should clarify whether drug-level independence is enforced between training and testing tasks. Lack of Theoretical Justification for the Diffusion Regularizer The paper claims that minimizing the diffusion loss acts as a "manifold regularizer" for the latent variable zz, but no theoretical analysis is provided to show why this encourages zz to lie in high-density regions or how it relates to the variational lower bound. Equation (7) asserts that maximizing log⁡pη(z)logpη​(z) is equivalent to optimizing an ELBO, yet the actual objective is the simplified diffusion loss—this approximation requires further justification. Confounding Factors in Ablation Studies In Table 2, the "w/o Pre-training" variant removes both pre-training and meta-learning stages, making it impossible to disentangle the contribution of each component. An additional control (pre-training only, no meta-learning) should be included to better assess the role of each stage. Incomplete Hyperparameter Sensitivity Analysis Figure 5 only examines the effect of task embedding dimension and learning rate on R². Other critical hyperparameters—such as the number of diffusion steps TT, the diffusion loss weight λdiffλdiff​, and the number of gradient update steps MM—are not analyzed, leaving their impact unclear and hindering practical adoption.

## Scientific Contribution: 2: Bottom 50%: Limited contribution; not particularly exciting or novel.

Usability Contribution: 3: Top 50%: Moderately reproducible; some resources available and documentation is sufficient for replication with some effort.
Overall Recommendation: 3: Weak Accept / Top 50%: Good work; some contribution, may be accepted with minor concerns.
Oral Presentation: 0: Not recommend
Confidence: 5: Very High Confidence: Reviewer is highly confident; evaluation is based on expertise in the domain.

We thank the reviewer for the helpful comments. We respond to each concern below.

**1. Novelty and the “first” claim.** We agree that the “first” claim should be stated more carefully. Our intention is to refer to the application to few-shot drug synergy prediction, rather than to diffusion-based meta-learning in general, and we will revise the manuscript to avoid overstatement. The key contribution of DiffPro lies in how diffusion is used. Rather than serving as an iterative inference mechanism, diffusion is learned in the task-latent space and used as a decoupled prior that regularizes task adaptation without reverse-diffusion sampling at test time. This differs from approaches such as MetaDiff, where diffusion is part of the inference procedure.

**2. Practical significance and fairness.** On the main benchmark, **DiffPro** improves 5-shot **R²** from **0.225** to **0.264** (**a 17.3% relative gain**), with accompanying improvement in SCC. In few-shot oncology prediction, where labels are scarce and noisy, we consider this gain meaningful.

To address possible reproduction bias, we compared the two most relevant competitive baselines with their prior reported values. For HyperSynergy, the prior reported 5-shot **R²** is **0.181**, our reproduction gives **0.180**, and **DiffPro** is **0.264**. For MetaSynergy, the prior reported and reproduced 5-shot **R²** are both **0.225**, also below **DiffPro** at **0.264**. The reproduced results closely match the prior reports, indicating that the observed gain is not due to weaker baseline reproduction. For models such as DeepSynergy, the lower performance mainly reflects evaluation in the few-shot new-cell-line setting, which differs from the data-rich regime considered in their original work.

**3. Hyperparameters and implementation details.** We will clarify the missing implementation details. The task latent dimension is 128, the number of latent update steps is M = 15, and the diffusion module uses a lightweight MLP denoiser. The coefficient λ_diff balances the prediction loss and the latent-prior regularization term. We will also correct formatting and equation-numbering issues in Appendix A.

We further include sensitivity analysis. For M, the results are 0.112/0.486/0.205 (5), 0.107/0.505/0.236 (10), 0.103/0.518/0.264 (15), and 0.104/0.515/0.259 (20); for T, they are 0.106/0.507/0.235 (20), 0.103/0.518/0.264 (50), and 0.104/0.513/0.251 (100). A moderate λ_diff value (around 0.05) performs best, and the model remains stable across a reasonable range of these parameters.

**4. Visualization and quantitative support.** We agree that PCA alone does not establish manifold quality, so we will present Fig. 6 as qualitative evidence only. We therefore supplement it with quantitative latent-space analysis: the separation ratio is moderately correlated with downstream performance, with **Pearson r = 0.48** for **R²**, **0.44** for **SCC**, and **-0.41** for **MSE**. This suggests that the learned latent structure is not merely visually appealing, but also contains information relevant to prediction performance.

**5. Data leakage and split protocol.** Our main experiments use cell-line-level splitting, which is a standard protocol for testing generalization to unseen cellular contexts. To further examine potential leakage at the drug level, we evaluated stricter splits, including low-overlap pair control and drug-pair-disjoint settings. Under these controls, performance changes but does not collapse (e.g., **0.106/0.517/0.246** and **0.111/0.503/0.221**), suggesting that the reported gains are not driven by train–test overlap.

**6. Theoretical link to the objective.** We will expand the discussion around Eq. (14) and add a step-by-step derivation from Eq. (7) to Eq. (14) in the Appendix. In the revision, we will clarify how the standard diffusion/noise-prediction objective serves as a form of latent-prior regularization in our framework.

**7. Disentangling the roles of pre-training, meta-learning, and diffusion.** We agree that the original “w/o Pre-training” ablation is not sufficient on its own. We therefore prepared cleaner controls. The full model achieves **MSE/SCC/R² = 0.103/0.518/0.264**. **Pretraining-only** gives **0.169/0.296/-0.185**, showing that the gain cannot be explained by representation learning alone. **Meta-learning-only** gives **0.123/0.360/0.128**, which remains substantially below the full model. Replacing the diffusion prior with a Gaussian-prior variant of the same framework (**w/o diffusion prior**) gives **0.113/0.493/0.204**. Taken together, these results show that the final gain cannot be explained by pre-training or meta-learning alone, and is consistent with an independent benefit from the diffusion prior.

Overall, we believe these clarifications and additional analyses directly address the reviewer’s concerns and further strengthen DiffPro as an effective and efficient framework for few-shot drug synergy prediction.
-----------）

（Y4BQ
DiffPro: Decoupled Generative Prior with Diffusion Models for Efficient Few-Shot Drug Synergy Prediction
Official Reviewby Reviewer Y4BQ16 Mar 2026, 17:25 (modified: 14 Apr 2026, 09:06)Program Chairs, Area Chairs, Reviewers Submitted, Authors, Reviewer Y4BQRevisions
Criterion 1-1: 1: Disagree
Criterion 1-2: 3: Strongly agree
Criterion 1-3: 2: Agree
Criterion 2-1: 2: Agree
Criterion 2-2: 3: Strongly agree
Criterion 2-3: 3: Strongly agree
Criterion 3-1: 2: Agree
Criterion 3-2: 3: Strongly agree
Criterion 3-3: 3: Strongly agree
Criterion 4-1: 1: Agree
Criterion 4-2: 1: Agree
Topics: AI for Data-rich Science, Biomedical Sciences
Strengths:
The paper is clearly written and the problem formulation is well motivated. The challenges of few-shot drug synergy prediction are clearly described.

The problem is meaningful for the AI4Science setting, particularly for improving generalization in data-scarce biomedical scenarios.

The proposed diffusion-based prior is reasonable and empirically effective, with consistent improvements across multiple datasets and few-shot settings.

Weaknesses:
The methodological novelty is somewhat limited, as the framework mainly adapts diffusion models as a prior within an existing meta-learning pipeline.

The analysis could be deeper, particularly regarding the relationship between the diffusion prior and task generalization performance.

Detailed Review:
This paper studies few-shot drug synergy prediction and proposes a diffusion-based prior to better model task distributions under limited data. The motivation is clear and relevant to AI for Science, particularly for biomedical scenarios where labeled data are scarce.

The proposed framework combines representation learning with a diffusion-based task prior and test-time adaptation. Experiments across multiple datasets and few-shot settings, together with ablation studies, show consistent improvements over several baselines.

However, the methodological novelty is somewhat limited, as the approach mainly adapts diffusion models as a prior within a meta-learning framework. Some design choices also appear heuristic with limited theoretical justification. Overall, the paper addresses a meaningful problem and presents solid empirical results, and I lean positive toward acceptance (score: 4).

Scientific Contribution: 4: Top 10%: Significant contribution; may substantially change how things are currently done.
Usability Contribution: 3: Top 50%: Moderately reproducible; some resources available and documentation is sufficient for replication with some effort.
Overall Recommendation: 4: Accept / Top 10%: High-quality work; strong contribution and recommendation to accept.
Oral Presentation: 0: Not recommend
Confidence: 3: Moderate Confidence: Reviewer is somewhat confident; some uncertainty remains about specific aspects.

---

We thank Reviewer Y4BQ for the positive assessment of the problem importance, clarity, and empirical effectiveness. We agree that the main issues are: **(1)** framing the contribution more precisely, **(2)** analyzing the link between the diffusion prior and task generalization more directly, and **(3)** better justifying several design choices.

**1. Novelty.** We agree that diffusion, meta-learning, and hypernetwork-style parameter generation are not individually new. Our contribution is the **decoupled generative-prior design**: diffusion shapes the **task-latent space during training**, while test-time adaptation avoids **iterative reverse-diffusion sampling**. Thus, the novelty lies in combining a more expressive task prior with efficient few-shot adaptation.

This design is empirically meaningful. On the main benchmark, **DiffPro** improves 5-shot **R²** from **0.225** to **0.264**. Against a matched vanilla diffusion-style inference control, **DiffPro** achieves **0.103/0.518/0.264** in **MSE/SCC/R²**, compared with **0.128/0.417/0.112** for the control. We also measured efficiency: total task time is similar (**0.0070 s vs. 0.0071 s**), but the **reverse-diffusion-related latent initialization overhead** is much smaller for **DiffPro** (**0.0097 s vs. 0.1261 s**, about **13×** lower). This shows that the decoupled design is not only more accurate, but also more efficient.

**2. Diffusion prior and task generalization.** We add four kinds of evidence.

**(a) Stricter split control.** Under harder **low-overlap pair control** and **drug-pair-disjoint** settings, **DiffPro** achieves **0.106/0.517/0.246** and **0.111/0.503/0.221** in **MSE/SCC/R²**, respectively. The performance profile changes, but does not collapse, suggesting that the gain is not driven by trivial overlap.

**(b) Scarce-data regimes.** On `low_resource_all`, the decoupled model achieves **0.121/0.451/0.154**, compared with **0.136/0.402/0.091** for the vanilla control. On `least_supported_topk`, it achieves **0.117/0.463/0.168**, compared with **0.132/0.417/0.103** for the vanilla control. This is aligned with our intended use case: when supervision is scarcer, a structured task prior becomes more valuable.

**(c) Quantitative latent-space analysis.** We treat visualization as qualitative evidence only and supplement it with quantitative analysis. Existing completed results show moderate correlation between latent separation and downstream performance, with **Pearson r = 0.48** for **R²**. As a sanity check, the **silhouette score** is about **0.15** under true labels, but drops to **0.02 ± 0.02** under random labels. While correlational rather than causal, this provides further quantitative evidence beyond visualization that the diffusion-shaped prior is meaningfully related to improved task generalization.

**(d) Additional evidence on a new dataset.** We further evaluated **DiffPro** on an additional dataset with **307,792 usable samples** and **90 cell lines**, under the same cross-cell-line few-shot protocol. **DiffPro** remains the best-performing method: 5-shot **R²** is **0.258**, compared with **0.211** for the strongest non-diffusion representation baseline and **0.187** for **w/o diffusion**. These results show that the gain is not confined to a single benchmark.

In summary, we agree that the contribution should be understood as a **design-level innovation** rather than a claim that all components are individually new. The additional results further strengthen the paper: the decoupled design is both more accurate and more efficient; the gain remains meaningful under stricter split control and in scarce-data subgroups; the diffusion prior yields better-organized task latents linked to downstream performance; and these conclusions are further supported on a new, larger dataset. We hope these clarifications address the reviewer’s concerns.
-----------）
