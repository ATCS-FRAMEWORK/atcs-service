# Do Físico ao Digital — Arquitetura de Integridade e Persistência

**ATCS Tecnologias RF**  
Documento técnico — posicionamento de arquitetura e segurança

---

## 1. Premissa

Segurança da informação não começa no software. Começa no **elétron** — tensão, clock, barramento e hardware — e sobe em cadeia até firmware, boot, sistema operacional, aplicação e nuvem. Cada camada depende da integridade da camada inferior.

Corrigir software (patch de CVE) não remove persistência instalada abaixo do sistema operacional. Se o firmware, o barramento ou a identidade do dispositivo foram comprometidos, o adversário retorna por outra porta, usando a mesma raiz física.

---

## 2. Do Elétron ao Dado

![Do Físico ao Digital — Arquitetura de Integridade e Persistência](./assets/do-fisico-ao-digital.svg)

[Abrir visualização 3D interativa](https://atcs-framework.github.io/atcs-service/visualizacao-3d.html)
