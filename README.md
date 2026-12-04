<div align="center">

# iClothes

**O protótipo de um app de brechó: vitrine de peças, favoritos, carrinho e um perfil que mostra o impacto ecológico das suas compras.**

🇧🇷 Português · [🇺🇸 English](README.en.md)

[Portfólio](https://kiwizitos.vercel.app)

![Tipo](https://img.shields.io/badge/projeto-de%20estudo-9B9B9B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Android%20%7C%20iOS-02569B?style=flat-square)
![Status](https://img.shields.io/badge/status-protótipo%20concluído%20(2023)-6FCF97?style=flat-square)

</div>

> [!NOTE]
> **Projeto de estudo.** Protótipo de interface feito em 2023 para praticar Flutter. A loja e os dados são fictícios, e o app não é um produto em uso.

## O que é

O **iClothes** é o protótipo de um aplicativo para um brechó, uma loja de roupas usadas. A ideia é que comprar roupa de segunda mão seja tão simples quanto numa loja comum, e que a pessoa veja o bem que isso faz: o perfil tem um programa de fidelidade e uma página de impacto ecológico.

É um protótipo de interface. As peças vêm de uma lista fixa dentro do próprio app, sem servidor nem pagamento de verdade.

## O que dá pra fazer

- **Ver a vitrine** de peças em grade, separada por categoria (camisas, calças, vestidos, sapatos, acessórios).
- **Buscar** peças.
- **Abrir uma peça** e ver os detalhes.
- **Favoritar** peças e montar um **carrinho**.
- **Guardar suas medidas** para facilitar a escolha do tamanho.
- No perfil: **dados pessoais**, **programa de fidelidade**, **impacto ecológico**, **cupons** e informações da loja.

## Status

Protótipo concluído em 2023. Não recebe mais atualizações.

## Como foi feito

Feito em **Flutter**, que gera o app para Android e iOS a partir de um único código. O projeto é organizado por funcionalidade (`home`, `search`, `detail`, `profile`) e tem um tema próprio, com cores e tipografia (Inter e Poppins) centralizadas em `lib/core/theme`.

| Parte | Tecnologia |
| --- | --- |
| Linguagem e telas | Flutter, Dart |
| Organização | Pastas por funcionalidade, tema próprio |
| Dados | Lista de peças em JSON (`assets/json/item_list.json`) |
| Componentes extras | flutter_svg, badges, expandable |

## Rodar no seu computador

O projeto foi escrito para o Dart 2.18 (Flutter 3.3 a 3.7). Com essa versão do Flutter instalada:

```sh
flutter pub get
flutter run
```

Para rodar numa versão atual do Flutter, é preciso atualizar o `sdk` do `pubspec.yaml` para o Dart 3 e ajustar as dependências.

## Licença

Código sob a [licença MIT](LICENSE): pode ser estudado, copiado e reaproveitado, desde que o aviso de autoria seja mantido.

---

<sub>Feito por **Matheus Pinheiro** ([@kiwizitos](https://github.com/kiwizitos)) · [Portfólio](https://kiwizitos.vercel.app) · [LinkedIn](https://linkedin.com/in/kiwizitos)</sub>
