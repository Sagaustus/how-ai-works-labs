<!-- BEGIN GENERATED -->
# How AI Works Labs

Labs for **How AI Works**, a course for beginners with no computing background.
One lab per module: each runs a method on real data from a real project, then asks
you to change one thing and say what moved.

## Using them

Each notebook is self-contained — open any one without having run the others.

**In Google Colab:** click the badge at the top of a notebook and run the
first cell. It downloads the corpora it needs from CourseHub — no upload,
no login. If that server is unreachable it falls back to asking you to
upload them from this pack's `data/` folder.

**Locally:** put the notebook in the same folder as the CSVs and run it.
Needs `pandas`, `numpy`, `matplotlib`, `scipy`, `scikit-learn`, `statsmodels`.

**Inside CourseHub:** every notebook is also the 📓 Lab Notebook tab on its
lesson, next to the quiz. Nothing to install and no upload step.

## Data

Open data and public aggregates only: Statistics Canada, Canada's published
Algorithmic Impact Assessments, MasakhaNEWS, the UCI digits and SMS spam sets,
and tables derived from the author's own game and course projects. See
`data/PROVENANCE.md` for each file's source and licence.

| File | What it is |
|---|---|
| `sms_spam.csv` |  |
| `income.csv` |  |
| `cma_rent.csv` |  |
| `masakhanews.csv` |  |
| `digits.csv` |  |
| `aia_answers.csv` |  |
| `aia_systems.csv` |  |
| `commons_grid.csv` |  |
| `oware_matches.csv` |  |
| `motions.csv` |  |
| `judge_seats.csv` |  |
| `agreement_sample.csv` |  |
| `finetune_loss.csv` |  |
| `captions_sample.csv` |  |
| `corpus_sentences.csv` |  |
| `ai_mistakes.csv` |  |
| `quiz_stems.csv` |  |
| `mt_drafts.csv` |  |
| `mt_gold.csv` |  |
| `irpa_sections.csv` |  |
| `irpa_questions.csv` |  |
| `irpa_hidden.csv` |  |
| `review_sentences.csv` |  |
| `vader_lexicon.csv` |  |
| `spoken_digits.csv` |  |
| `spoken_waves.csv` |  |
| `federalist.csv` |  |
| `kg_edges.csv` |  |
| `aia_scores.csv` |  |
| `comment_labels.csv` |  |
| `art_judgments.csv` |  |
| `negotiations.csv` |  |
| `judge_halves.csv` |  |
| `dfi_synthetic.csv` |  |
| `diabetes.csv` |  |

## The notebooks

| # | Notebook | Technique |
|---|---|---|
| | **Module 01 — What AI Is** | |
| `m01` | [Rules Against Learning: Two Junk-Message Filters](notebooks/m01_rules_against_learning.ipynb) | hand-written rules vs a Naive Bayes filter; two kinds of mistake |
| `m01b` | [One Game, Many Domains](notebooks/m01b_one_game_many_domains.ipynb) | a tour of four AI domains in one real app: search, knowledge, perception, agents |
| `m01c` | [Challenge: A Filter You Would Trust](notebooks/m01c_challenge_a_filter_you_would_trust.ipynb) | open challenge: design a filter and defend its trade-off between missed junk and false alarms |
| | **Module 02 — Data, Tests and Agreement** | |
| `m02` | [Training, Testing and Agreeing](notebooks/m02_training_testing_agreeing.ipynb) | label leakage; train/test gap by tree depth; Cohen's kappa by hand |
| `m02b` | [Confusion, Precision, Recall and Kappa](notebooks/m02b_confusion_and_kappa.ipynb) | confusion matrix; precision and recall; threshold trade-off; kappa between two classifiers |
| `m02c` | [Challenge: An Honest Predictor](notebooks/m02c_challenge_an_honest_predictor.ipynb) | open challenge: predict housing stress without leakage, test on later years, justify every input |
| | **Module 03 — Predicting a Number: Linear Regression** | |
| `m03` | [A Line Through Income](notebooks/m03_a_line_through_income.ipynb) | ordinary least squares; slope and R squared; group-average vs regression imputation |
| `m03b` | [Slopes and Residuals on Open Health Data](notebooks/m03b_slopes_and_residuals.ipynb) | simple and multiple least squares; reading slopes; residual plots; test-set R squared |
| `m03c` | [Challenge: Filling Gaps Honestly](notebooks/m03c_challenge_filling_gaps_honestly.ipynb) | open challenge: impute hidden values several ways and report a total as a range of assumptions |
| | **Module 04 — Predicting a Category** | |
| `m04` | [Politics or Not, in Nigerian Pidgin](notebooks/m04_politics_or_not.ipynb) | TF-IDF + logistic regression; word weights; self-training with few labels |
| `m04b` | [The Odds of a Higher Impact Level](notebooks/m04b_odds_of_a_higher_impact_level.ipynb) | logistic regression on 26 public assessments; odds; leave-one-out; small samples |
| `m04c` | [Challenge: Which Fifty to Label?](notebooks/m04c_challenge_which_fifty_to_label.ipynb) | open challenge: choose which unlabelled articles to label (active learning) to train the best classifier |
| | **Module 05 — Rules from Data: Decision Trees and Random Forests** | |
| `m05` | [Growing Trees and Forests](notebooks/m05_trees_and_forests.ipynb) | depth-3 tree rules; random forest; permutation importance; calibration bins |
| `m05b` | [Trees and Forests on Open Health Data](notebooks/m05b_trees_on_open_health_data.ipynb) | tree rules; depth and overfitting; forest vs tree by cross-validation; impurity vs permutation importance |
| `m05c` | [Challenge: Honest Percentages](notebooks/m05c_challenge_honest_percentages.ipynb) | open challenge: make a forest's stated probabilities match what happened (calibration), scored by Brier score |
| | **Module 06 — Counting Evidence: Naive Bayes** | |
| `m06` | [Hamilton or Madison?](notebooks/m06_hamilton_or_madison.ipynb) | function-word rates; multinomial Naive Bayes; leave-one-out check; disputed papers |
| `m06b` | [Naive Bayes by Hand on Text Messages](notebooks/m06b_naive_bayes_by_hand.ipynb) | word likelihoods by counting; log-odds by hand; smoothing and the zero problem; over-confident probabilities |
| `m06c` | [Challenge: The Fewest Words](notebooks/m06c_challenge_the_fewest_words.ipynb) | open challenge: choose at most five function words that attribute every known Federalist paper |
| | **Module 07 — Neighbours and Boundaries: KNN and SVM** | |
| `m07` | [Neighbours and Margins](notebooks/m07_neighbours_and_margins.ipynb) | k-nearest neighbours; linear and RBF SVM; cosine nearest-neighbour search |
| `m07b` | [Find Similar Questions](notebooks/m07b_find_similar_questions.ipynb) | cosine nearest-neighbour search over a real quiz bank; near-duplicates; KNN vote with k; search without labels |
| `m07c` | [Challenge: Neighbours in Swahili](notebooks/m07c_challenge_neighbours_in_swahili.ipynb) | open challenge: tune a nearest-neighbour or SVM topic classifier for Swahili news; test once |
| | **Module 08 — Learning from Mistakes: Gradient Boosting and XGBoost** | |
| `m08` | [Boosting, Fairly Compared](notebooks/m08_boosting_fairly_compared.ipynb) | gradient boosting regression; XGBoost or histogram boosting; time split; staged predictions |
| `m08b` | [Boosting by Hand on Open Health Data](notebooks/m08b_boosting_by_hand.ipynb) | boosting by hand with stumps on residuals; learning rate; number of trees; early stopping on a validation set |
| `m08c` | [Challenge: Tune Without Peeking](notebooks/m08c_challenge_tune_without_peeking.ipynb) | open challenge: tune boosting with a time-respecting validation split; test once on later years |
| | **Module 09 — Finding Groups: K-Means and Hierarchical Clustering** | |
| `m09` | [Clustering Newcomers' Income Paths](notebooks/m09_clustering_income_paths.ipynb) | income paths by city x category; K-means and silhouette; Ward linkage dendrogram |
| `m09b` | [Clusters Are Not Classes](notebooks/m09b_clusters_are_not_classes.ipynb) | K-means on digit images; clusters against known labels; silhouette across k; Ward dendrogram of centres |
| `m09c` | [Challenge: Traditions from Influence](notebooks/m09c_challenge_traditions_from_influence.ipynb) | open challenge: hierarchical clustering of thinkers by shared influences; choose linkage and cut; name and defend groups |
| | **Module 10 — Density and Dimension: DBSCAN and PCA** | |
| `m10` | [Shadows and Crowds](notebooks/m10_shadows_and_crowds.ipynb) | PCA and variance explained; TF-IDF + SVD; HDBSCAN with planted duplicates |
| `m10b` | [Copies Before Topics](notebooks/m10b_copies_before_topics.ipynb) | exact and near duplicates; TF-IDF + SVD + HDBSCAN before and after removing copies; reading cluster members |
| `m10c` | [Challenge: A Map Worth Publishing](notebooks/m10c_challenge_a_map_worth_publishing.ipynb) | open challenge: a density-based topic map of news headlines that matches the topics and leaves little as noise |
| | **Module 11 — Things That Go Together: Association Rules** | |
| `m11` | [Answers That Travel Together](notebooks/m11_answers_that_travel_together.ipynb) | itemset counting; the Apriori property; support, confidence and lift |
| `m11b` | [Words That Travel Together](notebooks/m11b_words_that_travel_together.ipynb) | messages as baskets of words; Apriori by hand to size 3; support, confidence, lift; the rare-item trap |
| `m11c` | [Challenge: Five Rules Against Junk](notebooks/m11c_challenge_five_rules_against_junk.ipynb) | open challenge: a junk filter of at most five association rules, found on a training half and tested once |
| | **Module 12 — Trial and Reward: Bandits, Q-Learning and SARSA** | |
| `m12` | [The Tram and the Table](notebooks/m12_the_tram_and_the_table.ipynb) | Thompson sampling vs epsilon-greedy; A* on a grid; tabular Q-learning and SARSA |
| `m12b` | [The Cliff: Q-Learning against SARSA](notebooks/m12b_the_cliff.ipynb) | Sutton and Barto's cliff walk; tabular Q-learning vs SARSA; learned paths; reward while learning |
| `m12c` | [Challenge: A Moving Target](notebooks/m12c_challenge_a_moving_target.ipynb) | open challenge: a bandit strategy for arms whose payoffs drift over time; scored over 30 seeded worlds |
| | **Module 13 — Deep Reinforcement Learning and RLHF** | |
| `m13` | [Policies, Preferences and Padding](notebooks/m13_policies_preferences_padding.ipynb) | REINFORCE with a softmax policy; Bradley-Terry reward model; policy tuning with a KL penalty |
| `m13b` | [A Network on the Commons Floor](notebooks/m13b_a_network_on_the_commons.ipynb) | DQN with a replay buffer and a target network on the Commons grid; generalising to unseen starts; weights against a table |
| `m13c` | [Challenge: A Reward That Does Not Pad](notebooks/m13c_challenge_a_reward_that_does_not_pad.ipynb) | open challenge: build a reward model from biased preferences and a small audit so tuning raises quality, not padding |
| | **Module 14 — Neurons and Training** | |
| `m14` | [A Network from Scratch](notebooks/m14_network_from_scratch.ipynb) | numpy MLP; softmax cross-entropy; backpropagation by hand; SGD vs Adam; reading a loss curve |
| `m14b` | [Downhill by Hand](notebooks/m14b_downhill_by_hand.ipynb) | gradient descent by hand on one neuron; learning rate; rescaling; mini-batch SGD noise; Adam |
| `m14c` | [Challenge: The Smallest Reader](notebooks/m14c_challenge_the_smallest_reader.ipynb) | open challenge: the network with the fewest weights that reads 95% of test digits |
| | **Module 15 — Seeing Patterns: Convolutional Neural Networks** | |
| `m15` | [A CNN That Can](notebooks/m15_a_cnn_that_can.ipynb) | torch Conv2d + pooling on 8x8 digits; first-layer filters; resolution ablation |
| `m15b` | [Two Machines, One Label](notebooks/m15b_two_machines_one_label.ipynb) | agreement between two machine labellers (kappa); training a CNN on noisy labels; testing against clean ones |
| `m15c` | [Challenge: Read a Shifted Digit](notebooks/m15c_challenge_read_a_shifted_digit.ipynb) | open challenge: a CNN that reads digits moved by one pixel, without training on the test digits |
| | **Module 16 — Reading in Order: Recurrent Networks and LSTMs** | |
| `m16` | [Order Matters](notebooks/m16_order_matters.ipynb) | synthetic word-order task; bag-of-words logistic regression vs torch LSTM; real headlines |
| `m16b` | [A Small Tesseract](notebooks/m16b_a_small_tesseract.ipynb) | rendered text lines read as sequences of pixel columns; bidirectional LSTM with CTC; dark and light pages |
| `m16c` | [Challenge: Remember the First Word](notebooks/m16c_challenge_remember_the_first_word.ipynb) | open challenge: a recurrent network that carries the first token across 100 steps of filler |
| | **Module 17 — Attention: The Transformer** | |
| `m17` | [Attention by Hand, Tokens by Hand](notebooks/m17_attention_and_tokens.ipynb) | scaled dot-product attention; softmax weights; NFC vs NFD; regex vs whitespace tokenising |
| `m17b` | [Is This a Translation?](notebooks/m17b_is_this_a_translation.ipynb) | checking machine translation output: exact copies, reordered English, and why a back-translation score is fooled |
| `m17c` | [Challenge: Rank the Drafts](notebooks/m17c_challenge_rank_the_drafts.ipynb) | open challenge: a quality score for machine translations that needs no reference translation |
| | **Module 18 — Learning Without Labels** | |
| `m18` | [Three Exercises Without Labels](notebooks/m18_three_exercises.ipynb) | bigram next-token model and sampling; two-sided masked-word guess; InfoNCE contrastive encoder |
| `m18b` | [Keyword, Vector, or Both?](notebooks/m18b_keyword_vector_or_both.ipynb) | retrieval over a statute: keyword (TF-IDF) search, a vector search learned from the text itself (LSA), and rank fusion |
| `m18c` | [Challenge: Find the Right Section](notebooks/m18c_challenge_find_the_right_section.ipynb) | open challenge: the retrieval step of a legal assistant, tuned on 24 questions and scored once on 12 held out |
| | **Module 19 — Knowledge Graphs and Ontologies** | |
| `m19` | [Walking a Graph of Philosophers](notebooks/m19_walking_a_graph.ipynb) | directed graph of triples; neighbours; shortest paths; PageRank; coverage check |
| `m19b` | [Lineages and Rules](notebooks/m19b_lineages_and_rules.ipynb) | triple-pattern queries; reasoning by rule (transitive lineage); consistency checks; what a rule assumes; confidence |
| `m19c` | [Challenge: Predict the Missing Links](notebooks/m19c_challenge_predict_the_missing_links.ipynb) | open challenge: link prediction on the influence graph; hidden edges scored once by AUC |
| | **Module 20 — Rules and Logic: Expert Systems and Solvers** | |
| `m20` | [Rerun the Rules](notebooks/m20_rerun_the_rules.ipynb) | rule-based scoring; reproducing published outcomes; distance to threshold; SMT solver or search |
| `m20b` | [A Small Expert System](notebooks/m20b_a_small_expert_system.ipynb) | if-then rules with an audit trail; rule order and conflicts; moving a threshold; the claims it changes |
| `m20c` | [Challenge: Rules from an Auditor](notebooks/m20c_challenge_rules_from_an_auditor.ipynb) | open challenge: write at most six if-then rules that reproduce an auditor's decisions on invented claims |
| | **Module 21 — Search and Games** | |
| `m21` | [Searching Oware](notebooks/m21_searching_oware.ipynb) | game rules as code; minimax with alpha-beta; UCT Monte Carlo tree search; counting search work |
| `m21b` | [Five Ways Across the Commons](notebooks/m21b_five_ways_across_the_commons.ipynb) | breadth-first, uniform-cost, greedy best-first, A* and weighted A* on one grid; cells expanded against path length |
| `m21c` | [Challenge: Beat the Four-Move Player](notebooks/m21c_challenge_beat_the_four_move_player.ipynb) | open challenge: an Oware player that beats four-move alpha-beta within a time budget |
| | **Module 22 — Constraints, Optimisation and Evolution** | |
| `m22` | [Fewest Changes](notebooks/m22_fewest_changes.ipynb) | constraints and objective; exact search (CP-SAT or DP by group); genetic algorithm with penalties |
| `m22b` | [The Six-Nurse Week](notebooks/m22b_the_six_nurse_week.ipynb) | a roster as variables, domains and constraints; backtracking with and without forward checking; min-conflicts local search |
| `m22c` | [Challenge: A Four-Week Roster](notebooks/m22c_challenge_a_four_week_roster.ipynb) | open challenge: a legal four-week night roster that honours the most requests |
| | **Module 23 — Uncertainty and Bayes** | |
| `m23` | [Updating Beliefs About Judges](notebooks/m23_updating_beliefs.ipynb) | Beta-Binomial updating; credible intervals; Wilson intervals; prior sensitivity; base-rate fallacy |
| `m23b` | [Shares with Doubt](notebooks/m23b_shares_with_doubt.ipynb) | Beta posteriors from small samples; credible intervals; ranking with uncertainty; shrinkage toward a shared prior; base rates by hand |
| `m23c` | [Challenge: Twenty Articles Each](notebooks/m23c_challenge_twenty_articles_each.ipynb) | open challenge: estimate sixteen shares from twenty articles each; scored once against the full collection |
| | **Module 24 — Cause and Effect** | |
| `m24` | [Is It the Language or the City?](notebooks/m24_language_or_city.ipynb) | stratification; composition effects; fixed-effects regression by least squares; paired controlled test |
| `m24b` | [A World Where We Know the Answer](notebooks/m24b_a_world_where_we_know_the_answer.ipynb) | simulated confounding; naive vs stratified comparison; a randomised trial; Kaplan-Meier by hand with censoring |
| `m24c` | [Challenge: Find the Effect](notebooks/m24c_challenge_find_the_effect.ipynb) | open challenge: estimate a treatment's true effect from simulated observational records with confounders and a trap |
| | **Module 25 — Language: Understanding, Extracting, Labelling** | |
| `m25` | [Machines Labelling Comments](notebooks/m25_machines_labelling_comments.ipynb) | regex information extraction; Cohen's kappa between runs; test-retest; confidence bins |
| `m25b` | [Rules or Learning?](notebooks/m25b_rules_or_learning.ipynb) | lexicon sentiment with negation; a trained TF-IDF classifier; moving between domains; reading the errors |
| `m25c` | [Challenge: A Reader for Films](notebooks/m25c_challenge_a_reader_for_films.ipynb) | open challenge: a sentiment reader built from phone and restaurant reviews, tested once on film reviews |
| | **Module 26 — Vision** | |
| `m26` | [Judging the Judge](notebooks/m26_judging_the_judge.ipynb) | pass rates by gate; kappa between a vision model and OCR; audit of passes; threshold segmentation |
| `m26b` | [Find the Digits](notebooks/m26b_find_the_digits.ipynb) | object detection from scratch: a window classifier slid over a scene, non-maximum suppression, IoU, precision and recall |
| `m26c` | [Challenge: Count and Read](notebooks/m26c_challenge_count_and_read.ipynb) | open challenge: find and read every digit in 200 test scenes; scored by detection and reading together |
| | **Module 27 — Speech and Audio** | |
| `m27` | [Counting What Whisper Got Wrong](notebooks/m27_counting_whisper_errors.ipynb) | edit distance on words; WER; text normalisation; aligning and listing errors |
| `m27b` | [Which Digit Was Spoken?](notebooks/m27b_which_digit_was_spoken.ipynb) | waveform to spectrogram features; a spoken-digit classifier; testing on a voice never heard |
| `m27c` | [Challenge: Any Voice](notebooks/m27c_challenge_any_voice.ipynb) | open challenge: a spoken-digit recogniser that works for speakers it never heard; leave-one-speaker-out |
| | **Module 28 — Bodies in Worlds: Robotics and Embodied AI** | |
| `m28` | [A Planner That Slips](notebooks/m28_planner_that_slips.ipynb) | A* open loop vs closed loop replanning; reactive greedy walker; actuator noise |
| `m28b` | [Where Am I?](notebooks/m28b_where_am_i.ipynb) | a Bayes (histogram) filter: belief over positions, updated by noisy moves and noisy sensing; against dead reckoning |
| `m28c` | [Challenge: Through the Crowd](notebooks/m28c_challenge_through_the_crowd.ipynb) | open challenge: a walker that crosses the Commons with slipping wheels and wandering people, without bumping anyone |
| | **Module 29 — Many Agents** | |
| `m29` | [Cooperation, Bargains and Panels](notebooks/m29_cooperation_bargains_panels.ipynb) | iterated Prisoner's Dilemma round robin with a Q-learner; protocol comparison; majority panels |
| `m29b` | [Wise Panels and Herds](notebooks/m29b_wise_panels_and_herds.ipynb) | majority voting with independent and shared errors (Condorcet); seven classifiers as a panel; error overlap |
| `m29c` | [Challenge: A Better Bargainer](notebooks/m29c_challenge_a_better_bargainer.ipynb) | open challenge: a scripted negotiating agent that earns more against three kinds of opponent and still reaches deals |
| | **Module 30 — Generative AI** | |
| `m30` | [Two Generators from Scratch](notebooks/m30_two_generators.ipynb) | variational autoencoder; generative adversarial network; evaluating samples with a classifier |
| `m30b` | [A Generator That Fools Its Checker](notebooks/m30b_a_generator_that_fools_its_checker.ipynb) | word n-gram text generators; a style checker (Naive Bayes on function words) fooled by fluent nonsense; a second check for meaning |
| `m30c` | [Challenge: Every Digit, Believable, New](notebooks/m30c_challenge_every_digit_believable.ipynb) | open challenge: generate digits a reader believes, in all ten shapes, without copying the training digits |
| | **Module 31 — Explaining and Fairness** | |
| `m31` | [Explaining a Model and Auditing Its Errors](notebooks/m31_explaining_and_auditing.ipynb) | gradient boosting; permutation importance; one-feature-at-a-time local explanation; MAE by group |
| `m31b` | [Who Does the Model Miss?](notebooks/m31b_who_does_the_model_miss.ipynb) | error rates by group; false negatives and false positives; calibration within groups; group thresholds and their trade-off |
| `m31c` | [Challenge: Equal Odds](notebooks/m31c_challenge_equal_misses.ipynb) | open challenge: a housing-stress warning with equal miss and false-alarm rates for refugee and other streams, tested on later years |
| | **Module 32 — Safety, Privacy and Governance** | |
| `m32` | [Attack, Redact, Test](notebooks/m32_attack_redact_test.ipynb) | toy instruction-following judge; injection and fencing; regex redaction; a pass/fail test battery |
| `m32b` | [An Inventory from the Public Record](notebooks/m32b_an_inventory_from_the_public_record.ipynb) | a model inventory built from published impact assessments; safeguards by impact level; what self-reports cannot show |
| `m32c` | [Challenge: A Redactor That Does Not Leak](notebooks/m32c_challenge_a_redactor_that_does_not_leak.ipynb) | open challenge: redact names, phones, emails, SINs, addresses and birth dates from invented messages without blanking the rest |
| | **Module 33 — When AI Gets It Wrong** | |
| `m33` | [Sorting Mistakes, and Building One Check](notebooks/m33_sorting_mistakes.ipynb) | catalogue exploration; human vs reference categories with Cohen's kappa; a rule-based referee with tests |
| `m33b` | [Catch Mistakes by Abstaining](notebooks/m33b_catch_mistakes_by_abstaining.ipynb) | confident mistakes; a confidence threshold as a check; coverage against mistakes caught; where the check is blind |
| `m33c` | [Challenge: A Check for Each Kind](notebooks/m33c_challenge_a_check_for_each_kind.ipynb) | open challenge: programmatic checks that flag made-up citations, deals that do not add up, wrong sums and untranslated text |
| | **Module 34 — People and Machines** | |
| `m34` | [How Many Must a Person Check?](notebooks/m34_how_many_must_a_person_check.ipynb) | Wilson interval width by n; repeated sampling of a disagreement rate; pass/fail against a fixed line |
| `m34b` | [When People Defer](notebooks/m34b_when_people_defer.ipynb) | a simulated reviewer working with a machine; automation bias (deference); reviewing only the machine's unsure cases |
| `m34c` | [Challenge: Which Fifty?](notebooks/m34c_challenge_which_fifty.ipynb) | open challenge: spend 50 human checks to correct a machine's labels and estimate its error rate honestly |
| | **Module 35 — Capstone: Choose and Defend a Method** | |
| `m35` | [The Capstone Bench](notebooks/m35_capstone_bench.ipynb) | cross-validated AUROC; calibration bins; baseline; generator test; model card |
| `m35b` | [From Question to Model Card](notebooks/m35b_from_question_to_model_card.ipynb) | the whole method on open data: question, split, baseline, three models by cross-validation, one test, calibration, groups, a model card |
| `m35c` | [Challenge: Preregister, Then Test](notebooks/m35c_challenge_preregister_then_test.ipynb) | open challenge: write the plan first (question, inputs, model, metric, line, groups), lock it, then test once |

## Rebuilding

Notebooks are generated from `colab_pack/` in the coursehub repo.
Edit the content modules there, not the `.ipynb` files:

```bash
python colab_pack/build_pack.py --pack hai --check --zip
```

Every notebook is executed end to end as part of the build, so the worked
answers are known to reproduce the figures quoted in the course.

<!-- END GENERATED -->
