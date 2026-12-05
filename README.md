# Currículo Profissional em LaTeX — Pedro Henrique Pereira da Silva

Projeto de currículo profissional estruturado em **LaTeX**, otimizado para **sistemas ATS (Applicant Tracking Systems)** e processos seletivos de tecnologia com foco em **Desenvolvimento Back-end, Desenvolvimento de Software, Análise de Sistemas e Banco de Dados**.

## Estrutura do Projeto

```text
curriculo-profissional-latex/
├── main.tex                  # Documento principal que importa todas as seções
├── sections/
│   ├── resumo.tex            # Resumo profissional
│   ├── experiencia.tex       # Experiências profissionais
│   ├── projetos.tex          # Projetos no GitHub (TaskFlow, HelpDesk, DataPulse Finance)
│   ├── habilidades.tex       # Habilidades técnicas e competências comportamentais
│   ├── formacao.tex          # Formação acadêmica e certificados
│   ├── cursos.tex            # Cursos e qualificações
│   └── idiomas.tex           # Idiomas
├── assets/                   # Recursos auxiliares (se necessário)
├── output/                   # Diretório destinado ao PDF compilado
├── .gitignore
└── README.md
```

## Tecnologias Utilizadas

- **LaTeX** (`article` + `geometry`, `hyperref`, `titlesec`, `enumitem`, `xcolor`, `babel`)
- Compatível com **pdfLaTeX**, **XeLaTeX** e **Overleaf**

## Como Compilar

### Localmente (MiKTeX ou TeX Live)

```bash
pdflatex -output-directory=output main.tex
pdflatex -output-directory=output main.tex
```

*(Executar duas vezes garante que links e referências cruzadas sejam resolvidos corretamente.)*

### Via Overleaf

1. Faça upload de `main.tex` e da pasta `sections/` para um novo projeto no Overleaf.
2. Defina `main.tex` como documento principal.
3. Selecione o compilador **pdfLaTeX** ou **XeLaTeX** e clique em **Recompile**.

## Como Gerar uma Nova Versão

1. Edite apenas o arquivo correspondente em `sections/` (por exemplo, `sections/experiencia.tex` ou `sections/projetos.tex`).
2. Recompile `main.tex` para gerar o PDF atualizado em `output/main.pdf`.
