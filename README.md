# Genius Caption Generator

## Project Overview

A **state-aware, weight-driven caption generation system** that produces text captions based on user input, music metadata, and NLP interpretation. The system integrates:

* **User input + configurable weights**
* **Genius API data** (artists, albums, songs, lyrics, annotations)
* **LLM-based NLP** for semantic interpretation
* **HCI state controller** for mood, behavior, and tone guidance

It is **deterministic, testable, and fully inspectable** in JupyterLab, making it suitable for experimentation, debugging, and controlled caption synthesis.

## Features

* User-configurable weighting of:

  * Genius API data (artist, album, song, lyrics, annotations)
  * Caption generation influences (user input, API data, NLP transformation)
* Mood vs behavior state classification
* Tone and style selection (warm/playful, cold/edgy, neutral)
* Deterministic caption synthesis using weighted content blending
* Intermediate inspection of state, NLP abstraction, and API retrieval
* Supports fallback workflows if Genius API is unavailable

## Architecture

### Core Components

1. **JupyterLab UI**

   * Interactive input collection
   * Weight sliders and tone selection
   * Visualization of intermediate states

2. **Input Schema**

```json
{
  "user_text": "string",
  "data_priority_weights": {
    "artist": 0.2,
    "album": 0.2,
    "song_title": 0.2,
    "lyrics": 0.3,
    "annotations": 0.1
  },
  "generation_weights": {
    "user_input": 0.4,
    "api_data": 0.4,
    "llm_nlp": 0.2
  },
  "tone_preference": "warm_playful | cold_edgy | neutral",
  "optional_constraints": {
    "length": "short | medium | long",
    "explicit": false
  }
}
```

3. **State Controller**

   * Classifies user input along:

     * Mood vs Behavior
     * Experiencing vs Influencing
   * Guides caption tone, verbosity, and metaphor density

4. **Genius API Integration**

   * Search and retrieve artist, album, song, lyrics, and annotations
   * Normalize and score results based on relevance and user weights

5. **Data Prioritization Engine**

   * Computes weighted relevance scores
   * Selects top-N items for NLP interpretation

6. **NLP Interpretation Layer**

   * Extracts themes, emotional vectors, and key phrases
   * Does **not** generate captions or decide tone

7. **Caption Synthesis Engine**

   * Combines user input, API-derived content, and NLP abstractions using weighted formula:

     ```
     caption = user_input * U + api_data * A + LLM_transform * L
     ```
   * Applies tone/style rules post-generation

8. **Tone & Expression Filter**

   * Adjusts language for warm/playful, cold/edgy, or neutral tone
   * Fully reversible and deterministic

## Installation

```bash
git clone https://github.com/<username>/genius-caption-generator.git
cd genius-caption-generator
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

**Requirements:**

* Python 3.10+
* JupyterLab
* `requests`, `pydantic`, `openai` (or other LLM API), optional `sklearn` for clustering

## Usage

1. Launch JupyterLab:

```bash
jupyter lab
```

2. Open the main notebook and:

   * Input text
   * Configure weights for API data and generation
   * Select tone
   * Run cells to retrieve Genius API data, classify state, generate NLP abstractions, and synthesize captions

3. Inspect intermediate outputs for testing, debugging, and ablation experiments.

## Testing & Validation

* **Determinism Test:** Verify same input + weights → same caption
* **Weight Sensitivity Test:** Adjust one weight → observe controlled output change
* **State Misclassification Test:** Ensure mood vs behavior classification accuracy
* **API Degradation Test:** Validate fallback to user + NLP when Genius API is unavailable

## Design Principles

* **Deterministic:** Reproducible outputs given same inputs
* **Modular:** Separate state controller, API integration, NLP layer, and synthesis engine
* **Explainable:** Intermediate inspection in JupyterLab
* **Controlled:** User weights and tone selections govern caption style

## Future Enhancements

* Integration with vector embeddings for semantic similarity
* Support for multiple LLM backends
* Interactive dashboard for live experimentation
* Reinforcement-learning-driven policy for adaptive tone/style

## License

MIT License
