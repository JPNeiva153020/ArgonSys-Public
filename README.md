# ArgonSys

**Monitoramento ultraleve, diagnóstico local e manutenção reversível para Windows — construído em Rust nativo.**

> Repositório público de apresentação do produto.  
> **O código-fonte proprietário do ArgonSys permanece privado.** Consulte [COPYRIGHT.md](COPYRIGHT.md) e [PUBLIC_CODE_ALLOWLIST.md](PUBLIC_CODE_ALLOWLIST.md).

---

## O que é o ArgonSys?

![Arquitetura conceitual do ArgonSys](media/argonsys-architecture.svg)

O **ArgonSys** é uma ferramenta desktop para Windows projetada para responder com clareza a três perguntas do dia a dia:

1. **O que está consumindo CPU, memória e disco agora?**
2. **O que realmente pesa na inicialização do sistema?**
3. **Uma mudança aplicada trouxe melhoria mensurável — e pode ser revertida?**

---

## Diferenciais

- **Ultraleve por projeto:** interface desktop nativa em Windows (sem navegadores embutidos, sem Electron e sem renderização 3D pesada).
- **Sem drivers de kernel:** funciona em modo usuário comum para monitoramento, sem exigir elevação constante.
- **Somente-leitura por padrão:** separação clara entre observação, planejamento/simulação e aplicação explícita confirmada pelo usuário.
- **Reversibilidade:** foco em mudanças declarativas com backup prévio e restauração controlada.
- **Privacidade local:** processamento 100% offline, sem telemetria de uso e sem envio automático de dados para fora da máquina.
- **Pronto para assistentes locais:** integração opcional via protocolo local padrão (`stdio`, sem portas de rede abertas) em modo somente-leitura.

---

## Funcionalidades em Destaque

- **Painel Desktop e Overlay Compacto:** visualização principal em abas, barra superior compacta, cartão flutuante e pílula lateral (*Edge Dock*) com indicador de métricas e recolhimento automático.
- **Telemetria em Tempo Real:** uso e frequência nominal da CPU, RAM física e *commit*, volumes locais, taxa de leitura/escrita de disco, tráfego de rede (download/upload), GPU (quando suportado pelo Windows), saúde da bateria nos cartões flutuantes e visão de processos agrupados ou em relação pai → filho.
- **Auditoria de Inicialização e Armazenamento:** inventário de programas de inicialização (incluindo estado real do Gerenciador de Tarefas e verificação offline de assinatura digital) e análise de espaço em disco.
- **Benchmark Antes vs. Depois:** comparação estruturada entre capturas de referência em cenários semelhantes de uso.

---

## Tecnologias Utilizadas

- **Linguagem:** Rust
- **Plataforma:** Windows (APIs nativas em modo usuário)
- **Serialização / Contratos:** JSON estruturado (`serde` / `serde_json`)
- **Integridade:** SHA-256 (`sha2`)
- **Licenças de terceiros:** exclusivamente permissivas — veja [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

---

## Documentação Pública

- [Visão Geral e Diagrama Conceitual](docs/OVERVIEW.md)
- [Demonstrações e Capturas (dados fictícios)](docs/DEMO.md)
- [Roadmap Público](docs/ROADMAP.md)
- [Política de Segurança e Reporte Privado](SECURITY.md)
- [Direitos Autorais](COPYRIGHT.md)
- [Avisos de Terceiros](THIRD_PARTY_NOTICES.md)
- [Allowlist de Código Público](PUBLIC_CODE_ALLOWLIST.md)

---

## Status do Projeto

- **Versão atual do produto:** `1.4.0` (desenvolvimento privado)
- **Licença geral:** **Todos os direitos reservados** (`© 2026 João Pedro Neiva - ArgonSys`; não é open source) — consulte [COPYRIGHT.md](COPYRIGHT.md).
- **Contato:** canal privado via [GitHub Security Advisories](https://github.com/JPNeiva153020/ArgonSys-Public/security/advisories) (sem exposição de e-mail pessoal).
