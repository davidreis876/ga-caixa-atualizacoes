# Atualizações do GA Caixa

Daqui as caixas do GA Caixa descarregam as versões novas. Só guarda os ficheiros que o **painel de licenças** gera ao publicar uma versão. O código do programa não está aqui.

## O que está aqui

| Ficheiro | O que é |
| --- | --- |
| `<32 letras e números>.json` | Aviso da versão nova para uma associação: número da versão, revisão, data e novidades. |
| `<32 letras e números>.bin` | O pacote dessa associação, **cifrado**. Só a caixa dessa associação o consegue abrir e verificar. |
| `<32 letras e números>.exe.bin` | O programa para Windows (`GA-Caixa.exe`), **cifrado e assinado** pelo distribuidor. O programa só aceita esta assinatura. |
| `index.html` | Página pública de novidades (GA Caixa e Gestão Associativa). |
| `LEIA-ME.txt` | Nota da última publicação (versão, data e número de associações). |

Os nomes dos ficheiros não dizem de que associação são, e os pacotes não se abrem sem a chave de cada licença. Quem vir este repositório não fica a saber que associações existem nem consegue usar os pacotes.

**Nunca pôr aqui:** o painel de licenças, o cofre, ficheiros `.ga`, ZIPs das associações, cópias de segurança, dados de sócios, PIN, palavras-passe ou o código do programa.

## Endereço para o painel

No painel de licenças, secção **Atualizações automáticas**, em **Endereço das atualizações**:

```
https://raw.githubusercontent.com/davidreis876/ga-caixa-atualizacoes/main
```

Toque em **Guardar endereço**. O endereço entra nas licenças emitidas a partir daí, por isso cada associação recebe **uma vez** um ZIP novo (ou um `.ga`) já com o endereço. Depois disso, as atualizações chegam sozinhas.

## Publicar uma versão nova

1. No painel, toque em **Publicar a versão … para as piloto** (ou **para todas**). O painel descarrega um ZIP.
2. Extraia o ZIP no computador.
3. Aqui no GitHub (no painel, **Abrir o GitHub para carregar** leva diretamente à página): **Add file › Upload files**, arraste **todos** os ficheiros extraídos e toque em **Commit changes**. O GitHub aceita até 100 ficheiros de cada vez.
4. Os ficheiros com o mesmo nome são substituídos. **Não apague os outros**: são das associações que não entraram nesta publicação.
5. No painel, toque em **Verificar publicação**: confirma, associação a associação, que os ficheiros novos já estão aqui. O GitHub pode demorar até 5 minutos a mostrar os ficheiros novos.
6. As caixas encontram a versão nova ao arrancar e de 6 em 6 horas.

Com associações piloto, repita os passos com **Publicar para as restantes** depois de as piloto confirmarem, durante alguns dias, que está tudo bem.

## Se algo correr mal

- As caixas continuam a funcionar com a versão que têm, com ou sem internet.
- Um ficheiro alterado ou estragado é recusado pela caixa (a assinatura não confere) e nada muda.
- Para corrigir uma versão com problemas, publique uma versão nova corrigida no painel: as revisões só avançam.

## Página de novidades

Opcional: em **Settings › Pages**, escolha **Deploy from a branch**, ramo `main`, pasta `/ (root)` e **Save**. A página fica em `https://davidreis876.github.io/ga-caixa-atualizacoes/`.
