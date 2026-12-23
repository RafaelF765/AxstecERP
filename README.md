# AxstecERP — Releases e Atualizações

Repositório público oficial para distribuição dos instaladores e atualizações automáticas do **AxstecERP** (desktop Windows).

> O código-fonte do sistema é mantido em repositórios privados. Este repositório armazena apenas os binários de instalação e seus respectivos arquivos de verificação `SHA-256`.

## Como baixar e instalar

1. Acesse a aba **[Releases](https://github.com/RafaelF765/AxstecERP/releases)**.
2. Baixe o instalador `AxstecERP-Setup-<versao>.exe` e o arquivo `AxstecERP-Setup-<versao>.exe.sha256` da versão mais recente.
3. (Opcional) Valide a integridade no PowerShell:
   ```powershell
   Get-FileHash .\AxstecERP-Setup-<versao>.exe -Algorithm SHA256
   ```
4. Execute o instalador como Administrador e siga as instruções na tela.

## Atualização automática pelo sistema

A partir da aba **Parâmetros da empresa → Sobre** no AxstecERP:
1. Clique em **Verificar atualização**.
2. Caso exista uma versão mais recente publicada neste repositório, clique em **Baixar e instalar**.
3. O sistema baixa o `.exe`, valida automaticamente o **SHA-256** e executa o instalador com elevação (Windows).

Para garantir o funcionamento em instalações existentes, verifique se `config\app.properties` aponta para:

```properties
axstec.update.repo=RafaelF765/AxstecERP
```

## Requisitos mínimos

- **Windows 10/11 (64 bits)**
- **4 GB de RAM** (8 GB recomendado)
- Processador dual-core e **5 GB** de espaço livre em disco

## Como publicar uma nova versão (mantenedores)

```bash
cd erp-front/installer/windows
./build-installer.sh <versao>
./publish-release.sh <versao> RafaelF765/AxstecERP
```

## Licença

Os arquivos de distribuição deste repositório seguem a licença MIT ([LICENSE](LICENSE)). O uso comercial do software AxstecERP é regido pela licença própria da instalação/cliente.
