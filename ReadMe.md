# Faithfull Client

**Cliente não oficial para HaxBall, desenvolvido para PCs modestos.**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.1.0-blue)
![Plataforma](https://img.shields.io/badge/Windows-x64-0078D6)
![Distribuição](https://img.shields.io/badge/distribui%C3%A7%C3%A3o-port%C3%A1til-green)

O Faithfull Client é um cliente independente para HaxBall, construído com Electron. Este repositório é dedicado à distribuição das versões portáteis para Windows.

## Download

Acesse a aba [Releases](../../releases/latest) e escolha uma das versões:

| Versão | Arquivo | Características |
|---|---|---|
| Portable | `FaithfullClient-v1.1.0-win64-Portable.exe` | Executável único; extrai os arquivos a cada abertura. |
| Pasta | `FaithfullClient-v1.1.0-win64.zip` | Extração única; inicialização mais rápida. |

**Recomendação:** use a versão em pasta em computadores com armazenamento eMMC ou quando quiser abrir o cliente mais rapidamente.

## Como usar

### Versão Portable
1. Baixe o arquivo `.exe` na seção Releases.
2. Abra o executável.
3. Configure o cliente no menu e acesse o HaxBall.

### Versão em pasta
1. Baixe o arquivo `.zip`.
2. Extraia todo o conteúdo para uma pasta.
3. Abra `Faithfull Client.exe` dentro da pasta extraída.

Não é necessário instalar Node.js para utilizar o cliente. Não execute o programa diretamente de dentro do ZIP.

### Aviso do Windows
Os arquivos não possuem assinatura digital. O Windows pode exibir um aviso do SmartScreen. Verifique a procedência do arquivo antes de executá-lo.

## Recursos

- Menu dedicado e perfis de configuração.
- Monitor de desempenho e diagnóstico.
- Opção para desativar efeitos dos menus do HaxBall.
- Prioridade acima do normal opcional para o jogo e a GPU.
- Modo competitivo opcional, com limite de FPS desativado.
- Opção de bloqueio de anúncios do Google, desativada por padrão.
- Instância única do cliente.

## Atalhos

| Tecla | Função |
|---|---|
| `F9` | Abrir monitor de desempenho |
| `F10` | Voltar ao menu |
| `F11` | Alternar tela cheia |
| `Ctrl+Shift+R` | Recarregar |
| `ESC` | Reservado ao HaxBall |

## Desempenho

O cliente oferece opções de ajuste, mas não há garantia de ganho de FPS ou redução de input lag. Utilize o monitor F9 para comparar as configurações no seu computador.

Nos testes de desenvolvimento em Linux, sem GPU e com jogo simulado, a versão 1.1.0 não apresentou menor consumo de RAM que a 0.1.0.

O modo competitivo vem desativado por padrão e pode causar travamentos ou engasgos. Se houver problemas, desative-o no menu. O bloqueio de anúncios também pode afetar o funcionamento do jogo.

## Segurança e limitações

O projeto utiliza isolamento de contexto, sandbox, restrições de navegação e permissões. Ainda assim, esta versão não foi validada em salas reais do HaxBall nos testes documentados.

- O teste de rede mede a conexão com o site, não o ping da sala.
- O FPS exibido pelo monitor representa a frequência de `requestAnimationFrame`.
- Os ajustes de vídeo do HaxBall devem ser feitos dentro do jogo.
- Mudanças no site podem afetar alguns ajustes.
- Não há atualização automática.

## Sobre

Projeto independente e não oficial, sem afiliação com os desenvolvedores do HaxBall.

## Relatar problemas

Abra uma [Issue](../../issues) informando a versão utilizada, a versão do Windows, a configuração do computador e uma descrição do problema.
