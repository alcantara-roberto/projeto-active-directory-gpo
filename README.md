# Projeto de Implantação de Active Directory e GPO - Windows Server 2019

## 1. Objetivo do Projeto
Este projeto tem como objetivo simular um ambiente corporativo utilizando o **Windows Server 2019** para implantação e configuração de **Active Directory (AD)** e **Políticas de Grupo (GPO)**.  
O ambiente inclui:
- Criação de usuários
- Aplicação de restrições via GPO
- Integração com uma máquina cliente Windows 10 para autenticação no domínio.

---

## 2. Ferramentas Utilizadas
- **VirtualBox** – Virtualização de máquinas
- **Windows Server 2019 Standard (Desktop Experience)** – Versão de avaliação (180 dias)
- **Windows 10** – Máquina cliente
- Rede interna do VirtualBox para comunicação entre servidor e cliente

---

## 3. Passo a Passo

### 3.1 Criação da Máquina Virtual do Windows Server
1. Criar nova VM no VirtualBox: Nome `Server2019`, 4 GB de RAM, 50 GB de disco.
2. Montar a ISO do Windows Server 2019.
3. Instalar a versão **Standard (Desktop Experience)**.
4. Criar conta de administrador e senha.

### 3.2 Configuração de Rede no Servidor
1. Configurar adaptador de rede para **Internal Network** ou **Host-Only**.
2. Definir IP fixo:
   - IP: `192.168.0.10`
   - Máscara: `255.255.255.0`
   - Gateway: `192.168.0.1`
   - DNS: `192.168.0.10`

### 3.3 Instalação e Configuração do Active Directory
1. Abrir **Server Manager > Add Roles and Features**.
2. Selecionar **Active Directory Domain Services (AD DS)**.
3. Após instalação, promover o servidor a **Controlador de Domínio**.
4. Criar novo domínio: `empresa.local`.

### 3.4 Criação de Usuários e OU
1. Abrir **Active Directory Users and Computers**.
2. Criar OU chamada **Funcionarios**.
3. Criar usuários:
   - João Silva – `joao.silva`
   - Maria Souza – `maria.souza`
4. Marcar **Password never expires**.

### 3.5 Criação e Aplicação de GPO
1. Abrir **Group Policy Management**.
2. Criar nova GPO chamada **Restringir Painel de Controle** na OU Funcionarios.
3. Editar política:
   - *User Configuration → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings*
4. Aplicar e atualizar políticas.

### 3.6 Configuração da Máquina Cliente
1. Criar nova VM com Windows 10 no VirtualBox.
2. Configurar adaptador de rede igual ao do servidor.
3. Entrar nas configurações do sistema e ingressar no domínio `empresa.local`.
4. Testar login com usuários do AD.

---

## 4. Resultados e Evidências
- Instalação do Windows Server:
![Instalação Windows Server](imagens/Instalando_VM.png)
![Instalação Windows Server](imagens/Instalando_VM2.png)

- Configuração de rede no Server:
![Configuração rede Server](imagens/configurando_rede_no_server.png)

- Configuração do AD:
![Configuração AD](imagens/configurando_ad.png)
![Configuração AD](imagens/configurando_ad2.png)
![Configuração AD](imagens/configurando_ad3.png)

- Criação de usuários:
![Criação Usuários](imagens/criacao_de_usuario.png)
![Criação Usuários](imagens/criacao_de_usuario2.png)
![Criação Usuários](imagens/criacao_de_usuario3.png)

- Aplicação de GPO:
![Aplicação GPO](imagens/aplicacao_de_gpo.png)
![Aplicação GPO](imagens/aplicacao_de_gpo2.png)
![Aplicação GPO](imagens/aplicacao_de_gpo3.png)

- Login no cliente:
![Login Cliente](imagens/login_no_cliente.png)
![Login Cliente](imagens/login_no_cliente2.png)

- Teste de política GPO ao tentar abrir o painel de controle:
![Teste Política GPO](imagens/teste_de_politica_do_GPO.png)

---

## 5. Conclusão
O projeto demonstrou a implantação e configuração de um ambiente de rede corporativo simulado com **Windows Server 2019, Active Directory e GPO**, permitindo o gerenciamento centralizado de usuários e políticas de acesso.
