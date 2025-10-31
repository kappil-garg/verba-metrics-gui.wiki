# Architecture

This section explains the layered architecture of **Verba Metrics GUI**, describing how services, engines, and supporting modules collaborate to deliver text analysis and machine learning functionality.

---

## Layers

The application follows a modular, layered architecture to maintain separation of concerns, enhance testability, and simplify maintenance.

### **1. Service Layer**
Spring-managed services coordinate workflows and expose coarse-grained operations to the UI.  
Examples:
- `ReadabilityAnalysisServiceImpl`
- `MLModelServiceImpl`

Services validate inputs, orchestrate engines and managers, and transform domain results into display-friendly models.

---

### **2. Engine Layer**
Focused algorithm execution components with minimal external dependencies.  
Examples:
- `SentimentCalculationEngine` – Lexicon-based sentiment analysis with negation, intensity, and phrase rules.  
- `ModelTrainingEngine` – Weka `RandomTree` training with 5-fold cross-validation.  
- `ModelEvaluationEngine` – Test-set metrics computation.  
- `ModelPredictionEngine` – Probability computation and heuristic confidence scoring.

Engines are designed for deterministic, repeatable operations with clear input–output contracts.

---

### **3. Calculator Layer**
Pure, stateless utilities that perform deterministic computations used by engines and services.  
Examples:
- `FleschReadingEaseCalculator`
- `FleschKincaidCalculator`
- `SentenceLengthCalculator`
- `SyllablePerWordCalculator`

These ensure numerical precision and encapsulate readability math and text metrics logic.

---

### **4. Manager Layer**
Cross-cutting utilities responsible for persistence, caching, and runtime coordination.  
Examples:
- `ModelFileManager` – Writes/reads serialized model binaries under `models/`.  
- Cache and file orchestration utilities.  
- Class value mapping for prediction outputs.

Managers abstract I/O operations and runtime state handling away from business logic.

---

### **5. Configuration Layer**
Holds all type-safe Spring Boot configuration bindings and tunables.  
Examples:
- `ReadabilityAnalysisProperties` – Coefficients, scaling factors, thresholds.  
- `MLModelProperties` – Model limits, performance thresholds, cache/file locations.  
- `SentimentRuleProperties` – Lexical negations, boosters, dampeners, and phrase lists.

This layer allows environment-level tuning without code modification.

---
