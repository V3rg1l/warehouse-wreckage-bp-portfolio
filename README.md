# Warehouse Wreckage (Study) — UE5 Blueprints (no assets)

**Resumo:** protótipo simples em primeira pessoa: lançar “cannonballs” e derrubar objetos em um galpão.  
Projeto usado no curso para praticar **Blueprints**, **física por massa**, **materiais** e **iluminação**.

## O que foi implementado
- **Blueprints-only** (sem C++ nesta fase).
- Conceitos: Branch/Comparisons, variáveis, funções/eventos, organização em **Level Blueprint**.
- **Física**: Simulate Physics + Mass (interação com projéteis).
- **Materiais/Iluminação**: ajuste de materiais e luz para feedback.
- **Input**: controle em primeira pessoa e disparo de projéteis.

## Blueprints/itens usados no estudo
> (Apenas referência textual; os arquivos .uasset não estão aqui.)
- `BP_Projectile` — projétil (“cannonball”) usado para empurrar/derrubar props.
- `BP_BarrelOrange` — barril com física (ex.: Simulate Physics + Mass).
- `Main.umap` — mapa de teste com os props organizados.

## Dependência externa (Fab / Marketplace)
Para abrir/rodar localmente, você precisa adicionar o pacote **gratuito** abaixo ao **seu** projeto:
- **Industry Props Pack 6** (autor: *SilverTM*, Fab):  
  https://www.fab.com/listings/b5603e44-e1b0-4346-9c3d-04887aa9f87d

> Este repositório **não inclui** os assets do Marketplace/Fab por razões de licença.  
> Baixe-os pelo **Epic Games Launcher** (Vault) ou **Fab** dentro do UE.

## Como reproduzir (UE 5.6)
1. Instale **Unreal Engine 5.6**.
2. Crie um projeto “First Person (Blueprint)” **ou** abra seu projeto de estudos.
3. **Adicione** o pacote *Industry Props Pack 6*:
   - **Epic Games Launcher → Biblioteca → Vault** → *Industry Props Pack 6* → **Add to Project**  
   **ou**  
   - No editor: **Window → Fab** → *My Items* → pesquise *Industry Props Pack 6* → **Add**.
4. Monte o cenário com os props (barris/caixas), ative **Simulate Physics** nos que desejar e use seu `BP_Projectile` para testes (disparo/impulso).

## Roadmap (próximos passos)
- HUD (munição/score) via UMG.
- Reset/Restart do level (botão/tecla).
- Versão **C++** do lançador de projéteis (projeto paralelo).

## Observações de licença
- Nenhum `.uasset/.umap` de Marketplace/Fab está neste repo.  
- Este repo é **educacional/portfólio** e contém apenas **textos**/instruções.

## Meta
- Unreal Engine: **5.6**
- Plataforma de desenvolvimento: Windows
