# 🐧 Laboratório Prático — Rocky Linux 10 no VirtualBox

Documentação da configuração do meu ambiente de estudos em Linux usando **Oracle VM VirtualBox** no Windows.

![Rocky Linux 10 rodando no VirtualBox](./rocky-linux-virtualbox.png)

## 🛠️ Ambiente Configurado
- **Sistema Host:** Windows
- **Hipervisor:** Oracle VM VirtualBox
- **Sistema Guest:** Rocky Linux 10 (Boot ISO com interface gráfica)
- **Disco Virtual:** ~40 GiB (`xfs` em `/dev/sda2`)

## ✅ Desafios Resolvidos na Prática (Troubleshooting)
- **Tipos de imagem ISO:** Diferenciação prática entre *Boot ISO*, *Minimal* e *DVD*, entendendo a necessidade de rede ativa durante a instalação pela *Boot ISO*.
- **Captura de Mouse e Teclado 60%:** Reconfiguração da *Host Key* no VirtualBox e navegação no instalador via teclado (`Tab`, `Espaço` e `Enter`).
- **Particionamento de Disco:** Limpeza de partições antigas e recuperação de espaço no disco virtual para formatação em `xfs`.
- **Backup de Ambiente:** Criação de *Snapshot* limpo no VirtualBox antes de iniciar os estudos de terminal e comandos.
