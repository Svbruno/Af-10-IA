# Af-10-IA
# Aplicação de RAG com Hugging Face

Projeto desenvolvido para a atividade semanal (Sala e Laboratório da Semana #10) sobre **RAG (Retrieval Augmented Generation)** utilizando a plataforma e bibliotecas do **Hugging Face** em Python.

## Integrantes
* Elias Henrique Felix Gomes
* Bruno Veronesi Silvestre
* Guilherme Enis
* Henrique Carlo Castilho Mangueira
* Renan Rubio

## Como o projeto funciona
1. Converte os documentos da base de conhecimento e a pergunta do usuário em vetores (*embeddings*) usando `sentence-transformers/all-MiniLM-L6-v2`.
2. Recupera os trechos mais relevantes por similaridade do cosseno.
3. Envia o contexto recuperado junto à pergunta para um modelo de geração de texto via `transformers` (`pipeline("text-generation")`).

## Arquivos do repositório
* `rag_huggingface.ipynb`: código em Python executado com os resultados.
* `apresentacao_rag.pdf`: apresentação em 3 slides explicando o problema, a solução e os resultados.

## Referências
* Hugging Face: https://huggingface.co/
* Modelo de embeddings (`all-MiniLM-L6-v2`): https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
* Documentação Hugging Face Transformers / Pipelines: https://huggingface.co/docs/transformers/main_classes/pipelines
