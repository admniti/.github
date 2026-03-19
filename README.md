# 🏢 SESI Bahia - Repositório Central de Tecnologia

Este repositório centraliza a documentação, padrões e o catálogo de sistemas que compõem o ecossistema digital do **SESI Bahia**. Nosso foco é a entrega de serviços de Saúde, Educação, Odontologia, Cultura e Lazer com robustez e escalabilidade.

---

## 🏗️ Arquitetura e Estrutura

Operamos sob uma arquitetura **SOA (Service-Oriented Architecture)**, garantindo a integração entre os diversos pilares do SESI. 

* **Integrações:** Centralizadas via API Gateway e Webhooks para comunicação entre sistemas internos e parceiros.
* **Ambiente Híbrido:** Sustentamos aplicações tanto em servidores **Windows** quanto **Linux**, otimizando o custo e a performance conforme a necessidade do serviço.
* **DevOps:** Ciclo de vida completo gerenciado via **Azure DevOps** (CI/CD), com gestão de artefatos em repositórios de imagem privados.

---

## 🛠️ Stack Tecnológica Principal

Embora o ecossistema seja vasto, a nossa base de desenvolvimento é padronizada em:

* **Backend & Web:** .NET (C#)
* **Frameworks:** ASP.NET MVC e Blazor (Server/WebAssembly)
* **Frontend:** Razor Pages e bibliotecas auxiliares de UI.
* **Dados:** SQL Server e integrações via APIs REST.

---

## 🚀 Fluxo de Desenvolvimento

Para manter a ordem no ambiente de desenvolvimento:

1.  **Padrão de Código:** Seguir as convenções padrão do C# (.NET Coding Conventions).
2.  **Versionamento:** * `main`: Produção (Somente via Pull Request aprovado).
    * `develop`: Ambiente de homologação e testes integrados.
    * `feature/*`: Desenvolvimento de novas funcionalidades.
3.  **Qualidade:** Todo código deve passar pelas esteiras de build do Azure antes do deploy em homologação.

---

## 🔐 Segurança e Boas Práticas

* **Credenciais:** Proibido o commit de strings de conexão ou chaves de API. Utilize o **Azure Key Vault** ou variáveis de ambiente no pipeline.
* **Acesso:** O provisionamento de novos acessos a bancos de dados ou servidores deve ser solicitado via chamado técnico.

---

## 📩 Contato e Suporte

Dúvidas técnicas, solicitações de integração ou suporte aos sistemas:

📧 **Gerência de Tecnologia (GDT):** [gdt@fieb.org.br](mailto:gdt@fieb.org.br)

---
> **SESI Bahia** - Eficiência técnica a serviço da indústria e da sociedade.
