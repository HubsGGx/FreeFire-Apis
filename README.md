<div align="center">

# **Free Fire APIs**

> **API simples e direta de Free Fire em JSON: perfil completo, check ban e nível Prime pelo UID, busca por nick e guilda, itens, imagens do visual e do cartão do jogador, amigos, guilda, carteira, tokens e inventário. Tudo por requisição `GET`, sem SDK.**

![API Online](https://img.shields.io/badge/API-Online-22c55e?style=for-the-badge)
![Base URL](https://img.shields.io/badge/Base%20URL-booyah.raizoku.com-2563eb?style=for-the-badge)
![JSON](https://img.shields.io/badge/Format-JSON-f59e0b?style=for-the-badge)
![No Key](https://img.shields.io/badge/Auth-No%20Key-9333ea?style=for-the-badge)

**Base URL**

```text
https://booyah.raizoku.com
```

</div>

---

## **Visão geral**

> **Consulta pública não pede chave nem token. Rota da própria conta pede uma autenticação: `uid` + `password` da conta guest, `access_token` ou `jwt_token`, só uma por vez.**

| Área | Endpoints |
|---|---|
| Jogador | `/GetPlayer`, `/CheckBan`, `/GetPrime`, `/SearchPlayer`, `/GetPassHistory` |
| Guilda | `/SearchClan`, `/GetClan`, `/ClanJoin`, `/ClanQuit` |
| Item e imagem | `/info-item`, `/items/<id>.png`, `/GetOneDb`, `/GetTwoDb`, `/clothes/<id>.png`, `/profileCard/<id>.png` |
| Conta | `/GetWallet`, `/GetHistoryLogin`, `/GetDynamicDuo`, `/GetToken`, `/RevokeToken`, `/GetSuspect` |
| Amigos | `/GetFriendList`, `/AddingFriend`, `/RemoveFriend`, `/AcceptFriend`, `/RejectFriend` |
| Inventário e visual | `/GetInventory`, `/GetOutfit`, `/ChangeOutfit`, `/ChangeCharacter`, `/EquipEmote`, `/EquipWeaponSkin`, `/ChangeAvatar`, `/EquipBackpack` |
| Serviço | `/`, `/GetMe`, `/GetBots` |

**Regiões aceitas:** `BR`, `US`, `SAC`, `NA`, `IND`, `BD`, `ID`, `ME`, `VN`, `TH`, `CIS`, `RU`, `PK`, `SG`, `EU` e `TW`. A disponibilidade de cada região depende das contas bot ativas nela. Confira em `/GetBots`.

```mermaid
flowchart LR
    A[SearchPlayer pelo nick] --> B[Pega o accountid]
    B --> C[GetPlayer com images=true]
    C --> D[Perfil + imagem do visual + cartão]
```

---

## **Início rápido**

### **1. Perfil do jogador, já com as imagens**

```bash
curl "https://booyah.raizoku.com/GetPlayer?uid=9333120359&region=BR&images=true"
```

### **2. Não sabe o UID? Busca pelo nick**

```bash
curl "https://booyah.raizoku.com/SearchPlayer?query=hubs&region=BR"
```

### **3. Nome e imagem de um item**

```bash
curl "https://booyah.raizoku.com/info-item?id=203000001"
```

### **4. Check ban pelo UID**

```bash
curl "https://booyah.raizoku.com/CheckBan?uid=345944084&region=BR&formatar=true"
```

### **5. Nível Prime pelo UID**

```bash
curl "https://booyah.raizoku.com/GetPrime?uid=345944084&region=BR"
```

> [!TIP]
> Nas rotas públicas você não precisa de conta, token nem chave. É só montar a URL e chamar.

---

## **Convenções**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `formatar` | `bool` | `true` devolve números com ponto (`1.234.567`), datas em `dd/mm/aaaa às hh:mm:ss` e ranks pelo nome. Sem ele, vem número cru e timestamp |
| `images` | `bool` | Inclui as imagens/links de imagem na resposta, nas rotas que aceitam |
| `forceRefresh` | `bool` | Só no `/GetPlayer`: ignora o cache e busca o perfil de novo |
| `lang` | `string` | Só no `/CheckBan`: idioma da consulta de ban, ex: `en` (padrão), `pt`, `es` |

Os nomes dos parâmetros não diferenciam maiúsculas de minúsculas. Valores booleanos aceitos: `true`, `1`, `sim`, `yes`, `on`.

**Autenticação da conta:** as rotas da própria conta aceitam **uma** destas formas:

| Forma | Parâmetros | Exemplo |
|---|---|---|
| Conta guest | `uid` + `password` | `/GetWallet?uid=123456789&password=SENHA` |
| Access token | `access_token` | `/GetWallet?access_token=ACCESS123` |
| JWT | `jwt_token` | `/GetWallet?jwt_token=eyJ...` |

Isso vale para **todas** as rotas da conta: carteira, histórico de logins, duo, amigos, guilda, inventário, visual, equipamentos e `/GetSuspect`. As únicas exceções são o `/GetToken`, que aceita as fontes da seção dele (incluindo `eat`), e o `/RevokeToken`, que só aceita `access_token`.

> [!WARNING]
> Envie **só uma** forma por vez. Misturar conta guest com token retorna `INVALID_AUTH`, e mandar um JWT dentro de `access_token` retorna `JWT_IN_ACCESS_TOKEN`. JWT vai em `jwt_token`.

> [!IMPORTANT]
> Senha e token vão na URL. **Não compartilhe o link** de uma requisição autenticada, porque quem tiver ele acessa a conta por essas rotas.

Toda rota JSON segue o mesmo padrão: `success` e `result` no sucesso; `success: false`, `error`, `message` e `solution` no erro. Campo vazio é omitido da resposta. Se não veio, o jogo não retornou valor para ele.

---

## **Endpoints**

### **1. Perfil do jogador**

> **Perfil completo pelo UID: dados básicos, ranks, guilda, capitão, pet, social, inventário do visual e, com `images=true`, as imagens prontas do visual e do cartão.**

```http
GET /GetPlayer?uid=9333120359&region=BR&images=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | ID da conta no jogo |
| `region` | `string` | Sim | Região da conta, ex: `BR` |
| `images` | `bool` | Não | Inclui `clothesCard`, `profileCard` e o inventário detalhado com imagens |
| `formatar` | `bool` | Não | Números, datas e ranks formatados |
| `forceRefresh` | `bool` | Não | Ignora o cache de 60 segundos e busca de novo |

**Resposta (resumida):**

```json
{
  "success": true,
  "result": {
    "clothesCard": {
      "png": "https://booyah.raizoku.com/clothes/MAC-jA1062dP.png",
      "jpg": "https://booyah.raizoku.com/clothes/MAC-jA1062dP.jpg",
      "webp": "https://booyah.raizoku.com/clothes/MAC-jA1062dP.webp"
    },
    "profileCard": {
      "png": "https://booyah.raizoku.com/profileCard/MAC-6o1eGEO9.png",
      "jpg": "https://booyah.raizoku.com/profileCard/MAC-6o1eGEO9.jpg",
      "webp": "https://booyah.raizoku.com/profileCard/MAC-6o1eGEO9.webp"
    },
    "basicInfo": {
      "accountId": "9333120359",
      "nickname": "hubs_field",
      "region": "BR",
      "level": 9,
      "exp": 5306,
      "rank": 301,
      "rankingPoints": 1000,
      "csRank": 301,
      "maxRank": 301,
      "csMaxRank": 301,
      "createAt": "1715550668",
      "lastLoginAt": "1790633087",
      "brPointsToNextRank": 100,
      "csPointsToNextRank": 1100,
      "xpInfo": {
        "levelText": "Conta level 9",
        "currentInLevel": 436,
        "totalInLevel": 1133,
        "toNextLevel": 697,
        "rate": 38.5
      }
    },
    "clanBasicInfo": { "...": "dados da guilda do jogador" },
    "captainBasicInfo": { "...": "dados do capitão da guilda" },
    "petInfo": { "id": 1300000113, "level": 1, "isSelected": true },
    "socialInfo": { "language": "LANGUAGEEN", "signature": "..." },
    "creditScoreInfo": { "creditScore": 100 },
    "inventory": {
      "characterId": 101000011,
      "characterName": "Moco",
      "characterImageOne": "https://booyah.raizoku.com/GetOneDb?uid=101000011&format=jpg",
      "characterImageTwo": "https://booyah.raizoku.com/GetTwoDb?uid=101000011&format=jpg",
      "clothes": [
        {
          "title": "Singlet (White)",
          "id": 203000001,
          "collection": "NONE",
          "rarity": "GREEN",
          "type": "Clothes",
          "ImageOne": "https://booyah.raizoku.com/GetOneDb?uid=203000001&format=jpg",
          "ImageTwo": "https://booyah.raizoku.com/GetTwoDb?uid=203000001&format=jpg"
        }
      ],
      "weaponSkinShows": [
        { "id": 907000001, "type": "Weapon Skin", "rarity": "PURPLE" }
      ]
    }
  }
}
```

| Bloco | Descrição |
|---|---|
| `clothesCard` / `profileCard` | Links das imagens geradas, só com `images=true` |
| `basicInfo` | Nick, nível, EXP, região, ranks BR/CS, pontos, likes, banner, avatar e datas |
| `clanBasicInfo` / `captainBasicInfo` | Guilda do jogador e capitão dela, quando houver |
| `petInfo` / `socialInfo` / `creditScoreInfo` | Pet equipado, idioma/assinatura e pontuação de crédito |
| `inventory` | Personagem, roupas equipadas e skins de arma em exibição |

No `basicInfo` também vêm calculados `brPointsToNextRank` e `csPointsToNextRank` (pontos que faltam para o próximo rank), `brPointsRate` e `csPointsRate` (percentual do caminho), `xpInfo` (EXP do nível) e `primeLevel`, quando a conta tem.

> [!NOTE]
> Sem `images=true`, o `inventory` vem cru: `characterId` e as listas `clothes`/`weaponSkinShows` só com os IDs. Com `images=true`, cada item vem detalhado com nome, raridade, coleção e links de imagem.

---

### **2. Check ban pelo UID**

> **Verifica se a conta está banida pelo UID, com os dados básicos do jogador junto. Se estiver banida, o `banInfo` traz o status e o tempo do ban.**

```http
GET /CheckBan?uid=345944084&region=BR&formatar=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | ID da conta no jogo |
| `region` | `string` | Sim | Região da conta, ex: `BR` |
| `formatar` | `bool` | Não | Datas formatadas em vez de timestamp |
| `lang` | `string` | Não | Idioma da consulta de ban. Padrão: `en` |

**Resposta (conta limpa):**

```json
{
  "success": true,
  "result": {
    "basicInfo": {
      "accountId": "345944084",
      "nickname": "ҳ̸lixingㅤxit",
      "level": 72,
      "region": "BR",
      "releaseVersion": "OB56",
      "createAt": "12/08/2018 às 19:00:17",
      "lastLoginAt": "29/12/2026 às 10:42:39"
    },
    "banInfo": {
      "isBanned": false
    }
  }
}
```

**Resposta (conta banida):** o `basicInfo` vem igual, e o `banInfo` ganha o status e o tempo:

```json
"banInfo": {
  "isBanned": true,
  "banStatus": "Banned for 6 months",
  "banPeriod": "6 months"
}
```

> [!NOTE]
> `banStatus` e `banPeriod` só aparecem quando a conta está banida. UID que não existe na região retorna `PLAYER_NOTFOUND`, igual ao `/GetPlayer`. Se a consulta de ban falhar, retorna `BAN_CHECK_FAILED`: tente de novo em instantes, não trate como conta limpa.

---

### **3. Nível Prime pelo UID**

> **Nível Prime da conta pelo UID: diamantes e custo estimado para atingir o nível, descrição, recompensas já desbloqueadas e o que falta para o próximo nível.**

```http
GET /GetPrime?uid=345944084&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | ID da conta no jogo |
| `region` | `string` | Sim | Região da conta, ex: `BR` |
| `formatar` | `bool` | Não | Diamantes com ponto e custo em `R$` formatado, ex: `120.000` e `R$ 3.764,74` |

**Resposta (conta Prime):**

```json
{
  "success": true,
  "result": {
    "basicInfo": {
      "accountId": "345944084",
      "accountName": "ҳ̸lixingㅤxit",
      "accountLevel": 72,
      "accountRegion": "BR",
      "primeLevel": 7
    },
    "primeInfo": {
      "isPrime": true,
      "isMaxLevel": false,
      "diamondsRequired": 120000,
      "estimatedCostBRL": 3764.74,
      "description": "O Prime nível 7 desbloqueia acesso antecipado a conteúdos e a exclusiva Loja Prime, com itens raros e limitados.",
      "rewardsUnlocked": [
        { "primeLevel": 1, "rewards": ["Avatar e Banner: Iniciante do Prime", "Placar de Destaque", "Símbolo Prime 1"] },
        { "primeLevel": 2, "rewards": ["Presentes", "Lista de Bloqueios Ampliada", "Símbolo Prime 2"] },
        { "primeLevel": 3, "rewards": ["Parede de Gel – Honra do Prime", "Espaço Extra de Traje", "Símbolo Prime 3"] },
        { "primeLevel": 4, "rewards": ["Emote: Fala Mais Alto", "+100 Vagas para Amigos", "Avatar e Banner: Avançado do Prime", "Símbolo Prime 4"] },
        { "primeLevel": 5, "rewards": ["Apelido Colorido", "Convite Prime", "Símbolo Prime 5"] },
        { "primeLevel": 6, "rewards": ["Animação do Perfil Prime", "Perfil Prime", "Símbolo Prime 6"] },
        { "primeLevel": 7, "rewards": ["Acesso Antecipado", "Loja Prime", "Avatar e Banner: Máximo do Prime", "Símbolo Prime 7"] }
      ],
      "nextLevel": {
        "primeLevel": 8,
        "diamondsRequired": 200000,
        "additionalDiamonds": 80000,
        "estimatedAdditionalCostBRL": 2498.89,
        "rewards": ["Moldura de Avatar Prime", "Compartilhamento de Traje", "Emblema Prime", "Símbolo Prime 8"]
      }
    }
  }
}
```

**Resposta (conta sem Prime):**

```json
{
  "success": true,
  "result": {
    "basicInfo": {
      "accountId": "9333120359",
      "accountName": "hubs_field",
      "accountLevel": 9,
      "accountRegion": "BR",
      "primeLevel": 0
    },
    "primeInfo": {
      "isPrime": false,
      "nextLevel": {
        "primeLevel": 1,
        "diamondsRequired": 100,
        "additionalDiamonds": 100,
        "estimatedAdditionalCostBRL": 4.49,
        "rewards": ["Avatar e Banner: Iniciante do Prime", "Placar de Destaque", "Símbolo Prime 1"]
      }
    }
  }
}
```

> [!NOTE]
> `diamondsRequired` e `estimatedCostBRL` são o total acumulado para atingir o nível atual. `additionalDiamonds` e `estimatedAdditionalCostBRL` são a diferença entre o patamar atual e o próximo. No Prime 8, `isMaxLevel` vem `true` e o bloco `nextLevel` não aparece. UID que não existe na região retorna `PLAYER_NOTFOUND`, igual ao `/GetPlayer`.

---

### **4. Buscar jogador pelo nick**

> **Busca contas pelo nome e devolve UID, nível, EXP, likes, banner, avatar e guilda de cada resultado.**

```http
GET /SearchPlayer?query=hubs&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `query` | `string` | Sim | Nick ou parte dele, até 64 caracteres |
| `region` | `string` | Sim | Região da busca |
| `formatar` | `bool` | Não | Números e datas formatados |

**Resposta:**

```json
{
  "success": true,
  "playersCount": 10,
  "result": [
    {
      "accountid": "9333120359",
      "accountName": "hubs_field",
      "LastLoginAt": "1790633087",
      "AccountRegion": "BR",
      "AccountLevel": 9,
      "accountExp": 5306,
      "accountLikes": 0,
      "bannerid": 901000329,
      "headpic": 902000361,
      "clanname": null
    }
  ]
}
```

> [!TIP]
> Achou o jogador aqui, pegue o `accountid` e chame o `/GetPlayer` para o perfil completo.

---

### **5. Buscar guilda pelo nome**

> **Busca guildas pelo nome: nível, slogan, capitão, membros, capacidade, pontos de atividade e requisitos.**

```http
GET /SearchClan?query=hubs&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `query` | `string` | Sim | Nome ou parte dele, até 64 caracteres |
| `region` | `string` | Sim | Região da busca |
| `formatar` | `bool` | Não | Números e datas formatados |

**Resposta:**

```json
{
  "success": true,
  "clansCount": 1,
  "result": [
    {
      "clanid": "1234567890",
      "clanName": "Hubs",
      "clanRegion": "BR",
      "clanLevel": 6,
      "clanSlogan": "Welcome!",
      "clanCaptainID": "987654321",
      "clanMembers": 35,
      "clanCapacity": 50,
      "CreatedAt": 1715550668,
      "activityPoints": 123456,
      "weeklyActivityPoints": 7890,
      "minLevelRequired": 20,
      "autoApproval": false
    }
  ]
}
```

---

### **6. Detalhes da guilda**

> **Dados completos de uma guilda pelo ID: membros, online, pontos de atividade e requisitos de entrada.**

```http
GET /GetClan?uid=1234567890&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | ID da guilda |
| `region` | `string` | Sim | Região da guilda |
| `formatar` | `bool` | Não | Números, datas e ranks mínimos pelo nome |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "ClanID": 1234567890,
    "ClanName": "Hubs",
    "ClanRegion": "BR",
    "ClanLevel": 6,
    "ClanSlogan": "Welcome!",
    "ClanCreatedAt": 1715550668,
    "ClanCaptainID": "987654321",
    "ClanMembers": { "Total": 35, "Capacity": 50, "Online": 4 },
    "ClanActivityPoints": { "Total": 123456, "Weekly": 7890 },
    "ClanRequirements": {
      "MinLevel": 20,
      "MinBrRank": 501,
      "MinCsRank": 501,
      "AutoApproval": false
    }
  }
}
```

---

### **7. Histórico de passes**

> **Todos os passes do jogador, do primeiro até o atual: nível alcançado em cada um e se ele tinha o passe elite.**

```http
GET /GetPassHistory?uid=9333120359&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` | `string` | Sim | ID da conta no jogo |
| `region` | `string` | Sim | Região da conta |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "Nickname": "hubs_field",
    "UID": "9333120359",
    "Region": "BR",
    "Level": 9,
    "historyEpInfo": [
      {
        "PassEvent": 54,
        "PassLevel": 120,
        "hasElitePass": true,
        "PassNamePtBr": "Nome do passe",
        "PassNameEn": "Pass name"
      }
    ]
  }
}
```

`PassLevel` é o nível alcançado naquele passe (`0` = não jogou) e `hasElitePass` diz se ele tinha o passe elite.

---

### **8. Informações do item**

> **Nome, tipo, coleção, raridade e links de imagem de qualquer item pelo ID.**

```http
GET /info-item?id=203000001
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | `string` | Sim | ID do item |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "details": {
      "title": "Singlet (White)",
      "itemId": 203000001,
      "iconName": "Icon_avatar_vest_1",
      "titleTwo": "Singlet (White)",
      "ImageOne": "https://booyah.raizoku.com/GetOneDb?uid=203000001&format=jpg",
      "ImageTwo": "https://booyah.raizoku.com/GetTwoDb?uid=203000001&format=jpg"
    },
    "classification": {
      "type": "CLOTHES",
      "collection": "NONE",
      "rarity": "GREEN"
    }
  }
}
```

`title`/`ImageOne` vêm do banco 1 e `titleTwo`/`ImageTwo` do banco 2, quando o item existe nele.

---

### **9. Imagens de item**

> **A imagem do item direto, no formato que você pedir. São dois bancos independentes: se um não tiver o item, tente o outro.**

```http
GET /items/203000001.png
GET /GetOneDb?uid=203000001&format=png
GET /GetTwoDb?uid=203000001&format=webp
```

| Rota | Descrição |
|---|---|
| `/items/<id>.png` | PNG direto do item, banco 1. `/image/<id>.png` redireciona para cá |
| `/GetOneDb` | Imagem do banco 1, no formato pedido |
| `/GetTwoDb` | Imagem do banco 2, no formato pedido |

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `uid` ou `id` | `string` | Sim | ID do item |
| `format` ou `formato` | `string` | Não | `jpg` (padrão), `jpeg`, `png`, `webp`, `bmp`, `gif` ou `tiff` |

> [!NOTE]
> Banner é servido do nosso banco de templates. Se ainda não estiver cadastrado, a resposta é `BANNER_NOTFOUND`.

---

### **10. Imagem do visual e cartão do jogador**

> **As imagens geradas pelo `/GetPlayer?images=true`: o visual completo do personagem com cada peça destacada, e o cartão com avatar, banner, nick, guilda e nível.**

```http
GET /clothes/MAC-jA1062dP.png
GET /profileCard/MAC-6o1eGEO9.png
```

- O link vem pronto no `/GetPlayer` com `images=true`, nos formatos `png`, `jpg` e `webp`. É só trocar a extensão.
- O código tem o formato **`MAC-XXXXXXXX`** (8 letras/números depois do `MAC-`).
- O link vale por **7 dias**. Expirou, chame o `/GetPlayer` de novo para gerar outro.

> [!IMPORTANT]
> Essas imagens só existem a partir de um `/GetPlayer` com `images=true`. Não dá para montar o link na mão: sem o registro gerado, a resposta é `CLOTHES_NOTFOUND` ou `PROFILE_NOTFOUND`.

---

### **11. Status do serviço**

> **Versão do jogo atendida, desenvolvedores e estatísticas gerais do serviço: requisições do dia, total, tempo médio de resposta e uptime.**

```http
GET /
```

**Resposta:**

```json
{
  "success": true,
  "result": {
    "ReleaseVersion": "OB56 - 1.135.11",
    "Developers": "@HubsGGx • @YoshGGx",
    "TelegramChannel": "https://t.me/M4niacNews",
    "ServiceStatus": {
      "DailyRequests": "1.234",
      "TotalRequests": "56.789",
      "AverageResponseTime": "120ms",
      "Uptime": "2 days • 3 hours • 10 minutes",
      "Status": "online"
    }
  }
}
```

---

### **12. Suas estatísticas**

> **Estatísticas das requisições feitas nesta sessão: total, sucesso, latência e últimas rotas chamadas.**

```http
GET /GetMe?formatar=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `formatar` | `bool` | Não | Números e datas formatados |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "BotActive": true,
    "LastRegion": "BR",
    "TotalCount": "12",
    "WindowCount": "3",
    "RequestStats": {
      "TotalRequests": "12",
      "SuccessfulRequests": "11",
      "FailedRequests": "1",
      "SuccessRate": 91.67
    },
    "LatencyStats": {
      "LastPing": 120.5,
      "AveragePing": 98.2,
      "LastResponseTime": 0.4,
      "AverageResponseTime": 0.35
    },
    "RecentActivity": {
      "LastEndpoints": ["/GetPlayer • 0.4s • RESPONSE OK"]
    }
  }
}
```

`WindowCount` é quantas requisições você fez no último minuto e `LastEndpoints` traz as últimas 3 rotas chamadas, com tempo e status.

---

### **13. Contas bot por região**

> **Quantas contas bot existem em cada região, quantas estão disponíveis e quantas caíram.**

```http
GET /GetBots
```

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountBot": [
      {
        "Accounts": "[2, 12345678901]",
        "Region": "BR",
        "TotalAccounts": "17",
        "AvailableAccounts": "1",
        "BannedAccounts": "16",
        "ServerLink": "https://client.us.freefiremobile.com"
      }
    ]
  }
}
```

Em `Accounts`, o primeiro número é o limite de contas ativas da região e os seguintes são os UIDs das contas bot no pool. Só aparecem as regiões que têm conta cadastrada.

---

### **14. Carteira da conta**

> **Moedas, diamantes, diamantes Gop, total de recargas e nível pago.**

```http
GET /GetWallet?uid=123456789&password=SENHA
GET /GetWallet?access_token=ACCESS123
GET /GetWallet?jwt_token=eyJ...
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `formatar` | `bool` | Não | Números e data formatados |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "PaidLevel": 5,
    "Wallet": {
      "Coins": 12345,
      "Diamonds": 350,
      "GopGems": 0,
      "TotalTopup": 1000,
      "LastTopupAt": 1790633087
    }
  }
}
```

Aceita `formatar=true` para números e data formatados.

---

### **15. Histórico de logins**

> **Últimos logins da conta: data, aparelho, arquitetura e memória.**

```http
GET /GetHistoryLogin?uid=123456789&password=SENHA
GET /GetHistoryLogin?access_token=ACCESS123
GET /GetHistoryLogin?jwt_token=eyJ...
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `formatar` | `bool` | Não | Data formatada e memória em MB |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "AccountPlatform": "Guest",
    "LoginsCount": 1,
    "Logins": [
      {
        "LoginAt": 1790633087,
        "Device": "SM-A305F",
        "Architecture": "arm64-v8a",
        "Memory": 4096
      }
    ]
  }
}
```

Aceita `formatar=true` (data formatada e memória como `"4.096 MB"`).

---

### **16. Duo Dinâmico**

> **Parceiro de Duo Dinâmico da conta: nome, nível do duo, pontuação e dias ativos. `/DynamicDuo` é o mesmo endpoint.**

```http
GET /GetDynamicDuo?uid=123456789&password=SENHA
GET /GetDynamicDuo?access_token=ACCESS123
GET /GetDynamicDuo?jwt_token=eyJ...
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `formatar` | `bool` | Não | Pontuação e data formatadas |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "DynamicDuo": {
      "PartnerID": "123456789",
      "PartnerName": "Parceiro",
      "Level": 4,
      "Score": 900,
      "DaysActive": 30,
      "CreatedAt": 1715550668,
      "Active": true
    }
  }
}
```

Aceita `formatar=true`. Conta sem duo retorna `DUO_NOT_FOUND`.

---

### **17. Lista de amigos**

> **Todos os amigos da conta, com nome, nível e região.**

```http
GET /GetFriendList?uid=123456789&password=SENHA
GET /GetFriendList?access_token=ACCESS123
GET /GetFriendList?jwt_token=eyJ...
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "FriendsCount": 1,
    "Friends": [
      {
        "AccountID": "123456789",
        "AccountName": "Amigo",
        "AccountLevel": 50,
        "AccountRegion": "BR"
      }
    ]
  }
}
```

---

### **18. Ações de amizade**

> **Enviar, remover, aceitar e recusar amizade. O `id` é o ID da conta do outro jogador no jogo.**

```http
GET /AddingFriend?id=123456789&uid=987654321&password=SENHA
GET /AddingFriend?id=123456789&access_token=ACCESS123
GET /AddingFriend?id=123456789&jwt_token=eyJ...
GET /RemoveFriend?id=123456789&access_token=ACCESS123
GET /AcceptFriend?id=123456789&access_token=ACCESS123
GET /RejectFriend?id=123456789&access_token=ACCESS123
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | `string` | Sim | ID da conta do outro jogador no jogo |
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |

| Rota | O que faz |
|---|---|
| `/AddingFriend` | Envia pedido de amizade para o `id` |
| `/RemoveFriend` | Remove o `id` da lista de amigos |
| `/AcceptFriend` | Aceita o pedido pendente do `id` |
| `/RejectFriend` | Recusa o pedido pendente do `id` |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "Action": "AddingFriend",
    "Sender": {
      "AccountID": "987654321",
      "AccountName": "Teste",
      "AccountRegion": "BR"
    },
    "Friend": {
      "AccountID": "123456789",
      "AccountName": "Amigo"
    }
  }
}
```

Erros comuns: `FRIEND_ALREADY` (já são amigos), `FRIEND_NOT_FRIEND` (não são amigos), `FRIEND_NO_REQUEST` (não há pedido pendente desse jogador) e `FRIEND_SELF` (tentou na própria conta).

---

### **19. Entrar e sair de guilda**

> **Pede para entrar numa guilda ou sai dela, usando a conta autenticada.**

```http
GET /ClanJoin?clan=1234567890&uid=123456789&password=SENHA
GET /ClanJoin?clan=1234567890&access_token=ACCESS123
GET /ClanJoin?clan=1234567890&jwt_token=eyJ...
GET /ClanQuit?clan=1234567890&access_token=ACCESS123
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clan` | `string` | Sim | ID da guilda |
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "ClanID": 1234567890,
    "ClanName": "Hubs",
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR"
  }
}
```

> [!NOTE]
> Se a guilda tiver aprovação manual, o `/ClanJoin` envia o pedido e a entrada depende do capitão aprovar. Erros comuns: `CLAN_OTHER_CLAN`, `CLAN_FULL`, `CLAN_REQUIREMENTS`, `CLAN_COOLDOWN` e `CLAN_NOT_MEMBER`.

---

### **20. Gerar token**

> **Gera ou converte o token da conta a partir de uma fonte: access token, conta guest, JWT ou EAT. Devolve JWT, access token, open ID e os prazos.**

```http
GET /GetToken?access_token=ACCESS123
GET /GetToken?uid=123456789&password=SENHA
GET /GetToken?jwt_token=eyJ...
GET /GetToken?eat=https://...eat=...
```

| Parâmetro | Descrição |
|---|---|
| `access_token` | Converte o access token em JWT |
| `uid` + `password` | Loga na conta guest e gera os tokens |
| `jwt_token` | Lê os dados de um JWT já existente |
| `eat` | Converte um link/token EAT |
| `formatar` | Datas formatadas em vez de timestamp |

> [!WARNING]
> Envie **só uma** fonte por vez. Nenhuma fonte retorna `TOKEN_SOURCE_MISSING`; mais de uma retorna `TOKEN_SOURCE_CONFLICT`.

**Resposta:**

```json
{
  "success": true,
  "result": {
    "source": "access_token",
    "account": {
      "accountId": "987654321",
      "nickname": "Teste",
      "releaseVersion": "OB56 - 1.135.11",
      "platform": "4",
      "region": "BR",
      "isEmulator": false,
      "emulatorScore": "0"
    },
    "TokensInfo": {
      "jwt": "eyJ...",
      "accessToken": "ACCESS123",
      "openId": "OPEN456",
      "refreshToken": "REFRESH789"
    },
    "TimesInfo": {
      "generatedJwtAt": 1790633087,
      "expiresJwtAt": 1790719487,
      "expiresJwtInSeconds": 86400
    }
  }
}
```

`source` diz a fonte usada (`access_token`, `uid_password`, `jwt` ou `eat`). `refreshToken` só vem da conta guest.

---

### **21. Revogar token**

> **Desloga e revoga um access token. Depois disso ele não funciona mais.**

```http
GET /RevokeToken?access_token=ACCESS123
```

**Resposta:**

```json
{
  "success": true,
  "result": {
    "revoked": true,
    "status": "Successfully logged out and revoked",
    "revokedAt": 1790633087,
    "account": {
      "accountId": "987654321",
      "nickname": "Teste",
      "region": "BR"
    }
  }
}
```

Token já inválido ou revogado retorna `REVOKE_INVALID_TOKEN`. Aceita `formatar=true`.

---

### **22. Inventário da conta**

> **Todos os itens que a conta possui, agrupados por tipo. Com `images=true`, cada item vem com nome, raridade, coleção e imagem.**

```http
GET /GetInventory?uid=123456789&password=SENHA&images=true
GET /GetInventory?access_token=ACCESS123&images=true
GET /GetInventory?jwt_token=eyJ...&images=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `images` | `bool` | Não | Detalha cada item com nome, raridade, coleção e imagem |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "total": 1500,
    "categories": { "CLOTHES": 800, "COLLECTION": 300 },
    "items": [
      {
        "id": 203000001,
        "type": "CLOTHES",
        "name": "Singlet (White)",
        "rarity": "GREEN",
        "collection": "NONE",
        "ImageOne": "https://booyah.raizoku.com/GetOneDb?uid=203000001&format=jpg",
        "ImageTwo": "https://booyah.raizoku.com/GetTwoDb?uid=203000001&format=jpg"
      }
    ]
  }
}
```

> [!NOTE]
> Sem `images=true`, a resposta é leve: `items` vem só com os IDs.

---

### **23. Visual equipado**

> **O que a conta está usando agora: personagem e cada peça do visual, por slot.**

```http
GET /GetOutfit?uid=123456789&password=SENHA&images=true
GET /GetOutfit?access_token=ACCESS123&images=true
GET /GetOutfit?jwt_token=eyJ...&images=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `images` | `bool` | Não | Detalha personagem e peças com nome, raridade e imagem |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "CharacterID": 101000011,
    "outfit": {
      "head": 211000003,
      "shoe": 205000001,
      "bottom": 204000001,
      "top": 203000001,
      "facepaint": 214000001
    },
    "character": { "id": 101000011, "name": "Moco" },
    "outfitDetails": {
      "head": { "id": 211000003, "name": "Jungle Hat", "rarity": "PURPLE" }
    }
  }
}
```

Os slots são `head`, `shoe`, `bottom`, `top` e `facepaint`. `character` e `outfitDetails` só vêm com `images=true`.

---

### **24. Trocar o visual e equipamentos**

> **Troca peça do visual, personagem, emote, skin de arma, avatar e mochila da conta autenticada. A conta precisa ter o item.**

```http
GET /ChangeOutfit?slot=top&NewId=203000001&access_token=ACCESS123
GET /ChangeCharacter?NewCharacterId=101000011&access_token=ACCESS123
GET /EquipEmote?NewEmote=909000001&access_token=ACCESS123
GET /EquipWeaponSkin?NewWeapon=907000001&access_token=ACCESS123
GET /ChangeAvatar?NewAvatar=902000001&access_token=ACCESS123
GET /EquipBackpack?Id=905000001&access_token=ACCESS123
```

| Rota | Parâmetro | Descrição |
|---|---|---|
| `/ChangeOutfit` | `slot` + `NewId` | Slot (`head`, `shoe`, `bottom`, `top`, `facepaint`) e ID da nova peça. `CharId` opcional, para forçar o personagem |
| `/ChangeCharacter` | `NewCharacterId` | ID do novo personagem. O visual atual é mantido |
| `/EquipEmote` | `NewEmote` | ID do emote |
| `/EquipWeaponSkin` | `NewWeapon` | ID da skin de arma |
| `/ChangeAvatar` | `NewAvatar` | ID do avatar |
| `/EquipBackpack` | `Id` | ID da skin de mochila |

Em todas essas rotas a autenticação é obrigatória, uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token`. Exemplo: `/ChangeOutfit?slot=top&NewId=203000001&uid=123456789&password=SENHA` ou `/EquipEmote?NewEmote=909000001&jwt_token=eyJ...`.

Os parâmetros aceitam apelidos: `new_id`/`id` no lugar de `NewId`, `char_id`/`character_id` no lugar de `CharId`, e `id` no lugar de `NewCharacterId`, `NewEmote`, `NewWeapon` e `NewAvatar`.

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "slot": "top",
    "newId": 203000001,
    "characterId": 101000011,
    "outfit": {
      "head": 211000003,
      "shoe": 205000001,
      "bottom": 204000001,
      "top": 203000001,
      "facepaint": 214000001
    }
  }
}
```

As outras rotas respondem no mesmo padrão, com o campo do que foi equipado: `newCharacterId`, `newEmote`, `newWeapon`, `newAvatar` ou `newBackpack`.

Erros comuns: `INVALID_SLOT`, `OUTFIT_ALREADY_SET` (já está equipado) e os `*_REJECTED` de cada rota, geralmente porque a conta não tem o item.

---

### **25. Enviar conta para análise**

> **Envia a conta autenticada para análise no servidor do jogo.**

```http
GET /GetSuspect?uid=123456789&password=SENHA&time=perm
GET /GetSuspect?access_token=ACCESS123&time=perm
GET /GetSuspect?jwt_token=eyJ...&time=perm
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| autenticação | `string` | Sim | Uma forma só: `uid` + `password` da conta guest, `access_token` ou `jwt_token` |
| `time` | `string` | Não | Duração da análise. Hoje só `perm` está disponível |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "nickname": "Teste",
    "accountId": "987654321",
    "region": "BR",
    "version": "OB56 - 1.135.11",
    "time": "perm",
    "duration": "permanent"
  }
}
```

---

## **Erros**

> **Todo erro segue o mesmo padrão: `success: false`, o código em `error`, a explicação em `message` e a dica em `solution`.**

```json
{
  "success": false,
  "error": "PLAYER_NOTFOUND",
  "message": "Player not found.",
  "solution": "Check the UID and region and try again."
}
```

| Código | Quando acontece |
|---|---|
| `MISSING_PARAMETERS` | Faltou um parâmetro obrigatório |
| `INVALID_UID` / `INVALID_CLAN` / `INVALID_ITEM` / `INVALID_FRIEND` | ID inválido |
| `INVALID_REGION` | Região inválida ou não suportada |
| `INVALID_QUERY` | Busca vazia ou com mais de 64 caracteres |
| `INVALID_FORMAT` | Formato de imagem não suportado |
| `INVALID_SLOT` / `INVALID_DURATION` | Slot do visual ou duração inválida |
| `METHOD_INVALID` | Método HTTP errado, use `GET` |
| `MISSING_AUTH` / `INCOMPLETE_AUTH` | Autenticação ausente ou conta guest incompleta |
| `INVALID_AUTH` | Mais de uma forma de autenticação ao mesmo tempo |
| `JWT_IN_ACCESS_TOKEN` | JWT enviado em `access_token`, use `jwt_token` |
| `AUTH_FAILED` / `MAJORLOGIN_FAILED` | A conta não autenticou / o jogo recusou o login |
| `MAJORLOGIN_ERROR` | Conta banida ou inexistente |
| `INVALID_TOKEN` / `TOKEN_EXPIRED` | Token ilegível ou expirado |
| `INSPECTOKEN_ERROR` / `EAT_CONVERT` | Falha ao inspecionar ou converter o token |
| `TOKEN_SOURCE_MISSING` / `TOKEN_SOURCE_CONFLICT` | Nenhuma ou mais de uma fonte no `/GetToken` |
| `JWT_UNREADABLE` | Não deu para ler o JWT |
| `REVOKE_FAILED` / `REVOKE_INVALID_TOKEN` | Falha ao revogar, ou token já inválido |
| `PLAYER_NOTFOUND` / `CLAN_NOTFOUND` | Jogador ou guilda não encontrada na região |
| `BAN_CHECK_FAILED` | Não deu para consultar o ban da conta, tente de novo |
| `SEARCH_NO_PLAYERS` / `SEARCH_NO_CLANS` | Nenhum resultado para a busca |
| `SEARCH_FAILED` / `CLAN_INFO` | Busca ou detalhes da guilda não completaram |
| `ITEM_NOTFOUND` / `ITEM_IMAGE` / `ITEM_UNAVAILABLE` | Item ou imagem dele indisponível |
| `BANNER_NOTFOUND` | Banner ainda não cadastrado |
| `ACCOUNTS_EMPTY` / `TOKEN_UNAVAILABLE` | Sem conta bot ou token válido na região |
| `REGION_UNAVAILABLE` | Região indisponível no momento |
| `RATE_LIMITED` | Muitas requisições para a região, espere um pouco |
| `NETWORK_ERROR` | Não conseguiu alcançar o servidor do jogo |
| `CLOTHES_NOTFOUND` / `PROFILE_NOTFOUND` | Imagem não encontrada ou expirada |
| `CLOTHES_RENDER` / `PROFILE_RENDER` | Não deu para gerar a imagem |
| `CLOTHES_UNAVAILABLE` / `PROFILE_UNAVAILABLE` | Imagem indisponível para esse jogador |
| `CLOTHES_IMAGE` / `PROFILE_IMAGE` | Link de imagem inválido |
| `CHARACTER_UNAVAILABLE` | Personagem ainda sem template de imagem |
| `FRIEND_SELF` | Tentou a ação na própria conta |
| `FRIEND_ALREADY` / `FRIEND_NOT_FRIEND` | Já são amigos / não são amigos |
| `FRIEND_NO_REQUEST` | Não há pedido pendente desse jogador |
| `FRIEND_LIST_FULL` | Lista de amigos cheia |
| `FRIEND_REJECTED` / `FRIEND_LIST_FAILED` | O jogo recusou a ação ou a leitura da lista |
| `CLAN_COOLDOWN` | Precisa esperar para trocar de guilda |
| `CLAN_OTHER_CLAN` / `CLAN_NOT_MEMBER` | Já está em outra guilda / não é membro dessa |
| `CLAN_FULL` / `CLAN_REQUIREMENTS` | Guilda cheia / não cumpre nível ou rank mínimo |
| `CLAN_REJECTED` / `CLAN_ACTION` | O jogo recusou a ação na guilda |
| `WALLET_FAILED` / `WALLET_NOT_FOUND` | Não deu para ler a carteira |
| `HISTORY_FAILED` / `HISTORY_NOT_FOUND` | Não deu para ler o histórico de logins |
| `DUO_FAILED` / `DUO_NOT_FOUND` | Não deu para ler o duo, ou a conta não tem um |
| `INVENTORY_FAILED` / `INVENTORY_EMPTY` | Não deu para ler o inventário |
| `OUTFIT_FAILED` / `OUTFIT_NOT_FOUND` | Não deu para ler o visual atual |
| `OUTFIT_REJECTED` / `OUTFIT_ALREADY_SET` | Troca recusada / item já equipado |
| `OUTFIT_NO_CHARACTER` | Nenhum personagem encontrado, envie `CharId` |
| `CHARACTER_REJECTED` / `EMOTE_REJECTED` / `WEAPON_REJECTED` | O jogo recusou a troca |
| `AVATAR_REJECTED` / `BACKPACK_REJECTED` | O jogo recusou a troca |
| `PAYLOAD_FAILED` | Não deu para enviar a conta para análise |

---

## **Regras e observações**

> **Resumindo: consulta pública é livre, rota da conta pede uma autenticação só, e campo que não veio é campo que o jogo não retornou.**

- **Tudo é `GET`** - parâmetros sempre na query string.
- **Cache curto nas consultas** - perfil, Prime, busca e passes ficam 60 segundos em cache, detalhes da guilda 30 segundos. No `/GetPlayer`, `forceRefresh=true` fura o cache.
- **Links de imagem expiram** - `clothes` e `profileCard` valem 7 dias. Expirou, gere de novo pelo `/GetPlayer?images=true`.
- **Região importa** - perfil, busca e guilda são por região. UID certo na região errada retorna não encontrado.
- **Rate limit é do jogo** - se a região tomar limite, a resposta é `RATE_LIMITED`. Espere um pouco e tente de novo.
- **Não compartilhe link autenticado** - senha e token vão na URL das rotas da conta.

---

## **Exemplo completo em JavaScript**

<details>
<summary><strong>Buscar pelo nick, pegar o perfil e mostrar a imagem do visual</strong></summary>

```js
const BASE = "https://booyah.raizoku.com";

// 1. Busca o jogador pelo nick
const search = await fetch(`${BASE}/SearchPlayer?query=hubs&region=BR`)
  .then((r) => r.json());

const uid = search.result[0].accountid;
console.log("UID:", uid);

// 2. Pega o perfil completo, já com as imagens
const player = await fetch(`${BASE}/GetPlayer?uid=${uid}&region=BR&images=true&formatar=true`)
  .then((r) => r.json());

const info = player.result.basicInfo;
console.log(info.nickname, "nível", info.level, "rank", info.rank);

// 3. Check ban do mesmo jogador
const ban = await fetch(`${BASE}/CheckBan?uid=${uid}&region=BR&formatar=true`)
  .then((r) => r.json());
console.log("Banido?", ban.result.banInfo.isBanned);

// 4. Nível Prime do mesmo jogador
const prime = await fetch(`${BASE}/GetPrime?uid=${uid}&region=BR`)
  .then((r) => r.json());
console.log("Prime:", prime.result.basicInfo.primeLevel);

// 5. Mostra a imagem do visual e o cartão
document.querySelector("#visual").src = player.result.clothesCard.png;
document.querySelector("#cartao").src = player.result.profileCard.png;
```

</details>

---

<div align="center">

> **booyah.raizoku.com - perfil, busca, guilda, itens e imagens de Free Fire em JSON, numa requisição só.**

</div>
