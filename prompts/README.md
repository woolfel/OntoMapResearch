# How to use the prompt

Use the example prompt to generate the initial concept ontology, binding ontology and competency questions. The prompt expects folders with the source tables, target tables and DBT transformations. The rationale for this approach is we start from a known baseline that has been validated by engineers. This keeps the scope focused and narrow. Rather than build ontologies from 100,000 feet (ie top-down), we start from the bottom.

In source data is concrete and defines the most granular level. As we add more sources, we need to make sure there any new concepts are updated in the concept ontology. Once the concept ontology is 99.99% complete, most of the changes will be in the binding ontology.

The competency questions is critical for validation and automation. LLM agents work better with explicit context. By using tools (ie python scripts) with ontologies, agents don't have to guess and hallucinate. 