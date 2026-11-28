# 🚀 MatchCV — Inteligência Artificial aplicada à empregabilidade

<p align="center">
  <strong>Encontre oportunidades compatíveis. Otimize seu currículo. Conquiste seu próximo emprego.</strong>
</p>

<p align="center">
  Uma plataforma inteligente de matchmaking profissional que conecta candidatos às oportunidades certas por meio de Inteligência Artificial e otimização de currículos para sistemas ATS.
</p>

---

## 📌 Sobre o projeto

O **MatchCV** é uma plataforma SaaS desenvolvida para tornar o processo de busca por oportunidades de emprego mais estratégico, inteligente e eficiente. (matchjobcv.lovable.app)

A proposta é utilizar Inteligência Artificial para analisar o perfil profissional dos candidatos, identificar oportunidades compatíveis e gerar versões personalizadas de currículos, otimizadas para sistemas ATS (*Applicant Tracking Systems*).

Diferentemente de plataformas tradicionais de busca de emprego, o MatchCV busca aproximar o perfil do candidato dos requisitos reais das vagas, oferecendo informações sobre compatibilidade, competências identificadas e oportunidades de melhoria.

O objetivo é transformar a procura por emprego em um processo orientado por dados, inteligência e personalização.

## 🎯 Objetivos

- Automatizar a análise de compatibilidade entre candidatos e vagas.
- Identificar competências técnicas e comportamentais relevantes.
- Gerar currículos personalizados para diferentes oportunidades.
- Melhorar a estrutura e a legibilidade dos currículos para sistemas ATS.
- Oferecer recomendações para desenvolvimento profissional.
- Centralizar o acompanhamento de oportunidades e candidaturas.

## ✨ Funcionalidades

### 🎯 Matchmaking inteligente

- Análise de compatibilidade entre currículo e descrição da vaga.
- Pontuação de compatibilidade de 0 a 100%.
- Identificação de requisitos atendidos e não atendidos.
- Mapeamento de habilidades técnicas e comportamentais.
- Recomendações de oportunidades alinhadas ao perfil profissional.

### 📄 Gerenciamento de currículos

- Upload de currículos.
- Extração e organização de informações profissionais.
- Edição de experiências e qualificações.
- Gerenciamento de diferentes versões.
- Personalização de currículos para oportunidades específicas.

### 🤖 Otimização ATS com IA

- Identificação de palavras-chave relevantes.
- Adequação do resumo profissional.
- Reorganização estratégica de competências.
- Melhoria das descrições de experiências.
- Análise de estrutura e legibilidade.
- Geração de versões personalizadas para cada vaga.

### 📊 Dashboard profissional

- Indicadores de oportunidades encontradas.
- Compatibilidade média com vagas.
- Histórico de candidaturas.
- Evolução das análises de currículo.
- Recomendações de desenvolvimento profissional.

### 📌 Gestão de candidaturas

- Organização de oportunidades favoritas.
- Acompanhamento de processos seletivos.
- Controle de status das candidaturas.
- Histórico de currículos utilizados.

## 🛠️ Tecnologias e ferramentas

O projeto utiliza o ecossistema de desenvolvimento do Lovable.

| Tecnologia | Aplicação |
|---|---|
| Lovable | Desenvolvimento da aplicação |
| React | Construção da interface |
| TypeScript | Tipagem e segurança do código |
| Tailwind CSS | Estilização |
| Shadcn UI | Design System e componentes |
| Lucide Icons | Iconografia |
| Lovable Cloud | Infraestrutura de backend, quando habilitada |
| Inteligência Artificial | Análise de vagas e otimização de currículos |

> As tecnologias e integrações efetivamente habilitadas devem ser atualizadas conforme a implementação do projeto.

## 🎨 Identidade visual

O MatchCV utiliza uma identidade visual moderna e minimalista, construída com foco em acessibilidade, clareza e experiência do usuário.

**Paleta de cores:**

| Cor | Código | Aplicação |
|---|---|---|
| Azul claro | `#60A5FA` | Elementos principais |
| Azul suave | `#DBEAFE` | Destaques e fundos |
| Azul escuro | `#1E3A5F` | Textos e títulos |
| Branco | `#FFFFFF` | Fundo principal |
| Amarelo claro | `#FEF3C7` | Destaques e recomendações |
| Cinza suave | `#F8FAFC` | Fundos secundários |

**Design System:** Shadcn UI.

## 🧠 Como funciona o MatchCV?

O fluxo principal da plataforma foi pensado em cinco etapas:

1. **Cadastro:** o usuário cria seu perfil profissional e informa suas experiências e competências.
2. **Análise:** a plataforma interpreta as informações do currículo.
3. **Matchmaking:** o sistema compara o perfil com os requisitos das oportunidades.
4. **Otimização:** a Inteligência Artificial gera uma versão personalizada do currículo para a vaga selecionada.
5. **Acompanhamento:** o usuário organiza suas oportunidades e acompanha suas candidaturas.

## 🏗️ Arquitetura e organização

A aplicação está sendo estruturada para separar responsabilidades e facilitar sua evolução.

```text
MatchCV/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── integrations/
│   ├── types/
│   ├── utils/
│   └── assets/
│
├── public/
│
├── package.json
├── tsconfig.json
└── README.md
```

> Estrutura ilustrativa, sujeita à organização efetivamente gerada pelo Lovable.

## 🔒 Segurança e privacidade

O projeto considera os princípios da Lei Geral de Proteção de Dados (LGPD).

Entre as diretrizes previstas estão:

- Proteção das informações pessoais e profissionais.
- Controle de acesso aos dados dos usuários.
- Políticas de segurança no banco de dados.
- Restrição de acesso a currículos e documentos.
- Transparência no tratamento de informações.
- Possibilidade de exclusão dos dados pessoais.

## 🚀 Como executar localmente

O projeto está sendo desenvolvido utilizando o Lovable como ambiente principal de criação e evolução da aplicação.

Para executar uma cópia local do código, após sincronizar ou exportar o projeto para o GitHub:

**1. Clone o repositório**

```bash
git clone https://github.com/SEU-USUARIO/MatchCV.git
```

**2. Entre no diretório**

```bash
cd MatchCV
```

**3. Instale as dependências**

```bash
npm install
```

**4. Configure as variáveis de ambiente**

Crie um arquivo `.env` seguindo as variáveis necessárias para as integrações habilitadas no projeto.

Não publique chaves privadas, tokens ou credenciais no repositório.

**5. Execute a aplicação**

```bash
npm run dev
```

Consulte também os scripts disponíveis no `package.json` e as configurações específicas do projeto.

## 🗺️ Roadmap

- [x] Concepção e definição da proposta do produto.
- [x] Definição da identidade visual.
- [x] Escolha do Shadcn UI como Design System.
- [ ] Implementação da autenticação.
- [ ] Desenvolvimento do perfil profissional.
- [ ] Gerenciamento e importação de currículos.
- [ ] Motor de matchmaking de vagas.
- [ ] Análise de compatibilidade com IA.
- [ ] Gerador de currículos ATS.
- [ ] Exportação em PDF e DOCX.
- [ ] Dashboard de indicadores.
- [ ] Gestão de candidaturas.
- [ ] Testes e validação.
- [ ] Publicação da versão inicial.

## 💡 Visão de futuro

O MatchCV nasce com a proposta de evoluir para um ecossistema inteligente de desenvolvimento profissional.

Entre as possibilidades de evolução estão:

- Integração com plataformas de recrutamento.
- Importação automatizada de oportunidades.
- Recomendações personalizadas de cursos e certificações.
- Análise de tendências do mercado de trabalho.
- Assistente de preparação para entrevistas.
- Acompanhamento inteligente de carreira.

## 👨‍💻 Autor

**Joubert Felipe Pinheiro**

Projeto desenvolvido com foco em Inteligência Artificial, desenvolvimento de software, automação e soluções tecnológicas aplicadas a problemas reais.

---

## 📄 Licença

A licença do projeto será definida antes da distribuição pública.

---

<p align="center">
  <strong>MatchCV</strong>
  <br/>
  <em>O próximo passo da sua carreira começa com o match certo.</em>
</p>
