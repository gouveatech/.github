<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gouveatech/.github/main/profile/assets/gt-logo-white.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gouveatech/.github/main/profile/assets/gt-logo-black.png">
    <img alt="GouveaTech" src="https://raw.githubusercontent.com/gouveatech/.github/main/profile/assets/gt-logo-black.png" width="150">
  </picture>
</p>

<p align="center">
  <strong>Desenvolvimento de Software e Automação com IA</strong><br>
  Brasil · <a href="https://gouveatech.dev.br">gouveatech.dev.br</a>
</p>

<p align="center">
  <a href="https://github.com/gouveatech">English</a> | <strong>Português (Brasil)</strong>
</p>

---

A GouveaTech é uma empresa brasileira de software. Projetamos e desenvolvemos software sob medida, aplicações web e sistemas administrativos para empresas. Automatizamos processos e integramos os sistemas que nossos clientes já usam. Aplicamos inteligência artificial onde ela resolve um problema real.

Também publicamos ferramentas open source: as que criamos para o nosso próprio trabalho e que acreditamos ser úteis a outros desenvolvedores.

### O que fazemos

- **Desenvolvimento de software sob medida**: sistemas construídos em torno de como cada negócio realmente funciona.
- **Aplicações web e sistemas administrativos**: plataformas de gestão, portais e ferramentas internas.
- **Automação e integração de sistemas**: conexão de APIs, serviços e fluxos de dados para eliminar trabalho manual.
- **Inteligência artificial aplicada**: assistentes, processamento de documentos e fluxos apoiados por IA, com supervisão humana.
- **Ferramentas open source**: ferramentas para desenvolvedores que usamos no dia a dia e mantemos de forma aberta.

### Projeto em destaque

#### [GouveaTech Code Audit](https://github.com/gouveatech/gouveatech-code-audit)

*Caracteres invisíveis. Riscos visíveis.*

Auditor de código-fonte offline para caracteres Unicode invisíveis, homóglifos, riscos de Trojan Source e artefatos de texto gerado por IA. Ele encontra o que a revisão de código não enxerga:

- **Caracteres invisíveis:** caracteres de largura zero e outros invisíveis, apontados por arquivo, linha, coluna e ponto de código.
- **Controles bidirecionais:** controles que fazem o código aparecer de um jeito e executar de outro (Trojan Source, CVE-2021-42574).
- **Homóglifos:** letras parecidas e suspeitas, como letras cirílicas se passando por latinas em identificadores.
- **Artefatos de IA:** restos de assistentes de IA, como links de rastreamento, marcadores de citação e texto oculto em TAGs Unicode.
- **Totalmente offline:** sem rede, sem telemetria e sem dependências além da biblioteca padrão do Python.
- **Correções seguras e supervisionadas:** aparecem primeiro como diff, valem só para comentários e prosa e são verificadas antes de qualquer gravação.
- **Integração ao seu fluxo:** Git, auditoria de metadados dos commits (`git-meta`), hooks opcionais, relatórios JSON para CI e integrações para agentes de IA de programação.

[Repositório](https://github.com/gouveatech/gouveatech-code-audit) · [Documentação em português](https://github.com/gouveatech/gouveatech-code-audit/blob/main/README.pt-BR.md) · [Versão mais recente](https://github.com/gouveatech/gouveatech-code-audit/releases/latest) · Licença MIT

```bash
pipx install git+https://github.com/gouveatech/gouveatech-code-audit@v1.1.0
gtaudit scan . --lang pt
```

### Contato

- **Site:** [gouveatech.dev.br](https://gouveatech.dev.br)
- **E-mail:** [contato@gouveatech.dev.br](mailto:contato@gouveatech.dev.br)
- **Contribuições:** veja as [orientações de contribuição](https://github.com/gouveatech/.github/blob/main/CONTRIBUTING.md) e o nosso [código de conduta](https://github.com/gouveatech/.github/blob/main/CODE_OF_CONDUCT.md)
- **Segurança:** relate vulnerabilidades de forma privada, conforme a nossa [política de segurança](https://github.com/gouveatech/.github/blob/main/SECURITY.md)
