# **Free Fire APIs**

> **API simples e direta de Free Fire em JSON: perfil completo, busca por nick e guilda, itens, imagens prontas do visual e do cartão do jogador, amigos, guilda, carteira, tokens e inventário. Tudo por requisição `GET`, sem SDK.**

![API Online](https://img.shields.io/badge/API-Online-22c55e?style=for-the-badge)
![Base URL](https://img.shields.io/badge/Base%20URL-apis.freefirelikes.com-2563eb?style=for-the-badge)
![JSON](https://img.shields.io/badge/Resposta-JSON-f59e0b?style=for-the-badge)
![Sem chave](https://img.shields.io/badge/Consultas-Sem%20chave-9333ea?style=for-the-badge)

**Base URL**

```
https://apis.freefirelikes.com
```

---

## **Visão geral**

> **As consultas públicas (perfil, busca, guilda, item e imagens) não pedem chave nem token. As rotas da própria conta pedem uma autenticação: `uid` + `password` da conta guest, `access_token` ou `jwt_token` — só uma por vez.**

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/` | Status do serviço |
| `GET` | `/GetMe` | Estatísticas das suas requisições nesta sessão |
| `GET` | `/GetBots` | Contas bot disponíveis por região |
| `GET` | `/GetPlayer?uid=&region=` | Perfil completo do jogador |
| `GET` | `/SearchPlayer?query=&region=` | Busca jogadores pelo nick |
| `GET` | `/SearchClan?query=&region=` | Busca guildas pelo nome |
| `GET` | `/GetClan?uid=&region=` | Detalhes de uma guilda |
| `GET` | `/history-passe?uid=&region=` | Histórico de passes do jogador |
| `GET` | `/info-item?id=` | Nome, classificação e imagem de um item |
| `GET` | `/items/<id>.png` | Imagem PNG direta do item |
| `GET` | `/GetOneDb?uid=&format=` | Imagem do item, banco 1 |
| `GET` | `/GetTwoDb?uid=&format=` | Imagem do item, banco 2 |
| `GET` | `/clothes/<id>.png` | Imagem do visual gerada pelo `/GetPlayer` |
| `GET` | `/profileCard/<id>.png` | Cartão do jogador gerado pelo `/GetPlayer` |
| `GET` | `/GetWallet` | Moedas, diamantes e nível pago da conta |
| `GET` | `/GetHistoryLogin` | Histórico de logins da conta |
| `GET` | `/GetDynamicDuo` | Parceiro de Duo Dinâmico da conta |
| `GET` | `/GetFriendList` | Lista de amigos da conta |
| `GET` | `/AddingFriend?id=` | Envia pedido de amizade |
| `GET` | `/RemoveFriend?id=` | Remove um amigo |
| `GET` | `/AcceptFriend?id=` | Aceita um pedido de amizade |
| `GET` | `/RejectFriend?id=` | Recusa um pedido de amizade |
| `GET` | `/ClanJoin?clan=` | Pede para entrar numa guilda |
| `GET` | `/ClanQuit?clan=` | Sai da guilda |
| `GET` | `/GetToken` | Gera/converte token da conta |
| `GET` | `/RevokeToken?access_token=` | Revoga um access token |
| `GET` | `/GetInventory` | Inventário completo da conta |
| `GET` | `/GetOutfit` | Visual equipado da conta |
| `GET` | `/ChangeOutfit?slot=&NewId=` | Troca uma peça do visual |
| `GET` | `/ChangeCharacter?NewCharacterId=` | Troca o personagem |
| `GET` | `/EquipEmote?NewEmote=` | Equipa um emote |
| `GET` | `/EquipWeaponSkin?NewWeapon=` | Equipa uma skin de arma |
| `GET` | `/ChangeAvatar?NewAvatar=` | Troca o avatar |
| `GET` | `/EquipBackpack?Id=` | Equipa uma skin de mochila |
| `GET` | `/GetSuspect` | Envia a conta para análise |

**Regiões aceitas:** `BR`, `US`, `SAC`, `NA`, `IND`, `BD`, `ID`, `ME`, `VN`, `TH`, `CIS`, `RU`, `PK`, `SG`, `EU` e `TW`. A disponibilidade de cada região depende das contas bot ativas nela — confira em `/GetBots`.

---

## **Início rápido**

### **1. Perfil do jogador, já com as imagens**

```
curl "https://apis.freefirelikes.com/GetPlayer?uid=9333120359&region=BR&images=true"
```

### **2. Não sabe o UID? Busca pelo nick**

```
curl "https://apis.freefirelikes.com/SearchPlayer?query=hubs&region=BR"
```

### **3. Nome e imagem de um item**

```
curl "https://apis.freefirelikes.com/info-item?id=203000001"
```

> [!TIP]
> Nas rotas públicas você não precisa de conta, token nem chave. É só montar a URL e chamar.

---

## **Convenções**

### **Parâmetros comuns**

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `formatar` | `bool` | `true` devolve números com ponto (`1.234.567`), datas em `dd/mm/aaaa às hh:mm:ss` e ranks pelo nome (`Heroic`, `Diamond 3`...). Sem ele, vem número cru e timestamp |
| `images` | `bool` | Nas rotas que aceitam, inclui as imagens/links de imagem na resposta |
| `forceRefresh` | `bool` | Só no `/GetPlayer`: ignora o cache e busca o perfil de novo |

Os nomes dos parâmetros não diferenciam maiúsculas de minúsculas (`Region`, `REGION` e `region` funcionam). Valores booleanos aceitos: `true`, `1`, `sim`, `yes`, `on`.

### **Autenticação da conta**

As rotas da própria conta (carteira, amigos, guilda, inventário, troca de visual etc.) aceitam **uma** destas formas:

| Forma | Parâmetros | Descrição |
| --- | --- | --- |
| Conta guest | `uid` + `password` | UID e senha da credencial guest |
| Access token | `access_token` | Access token da conta. Também aceita link EAT |
| JWT | `jwt_token` | JWT do jogo já gerado |

> [!WARNING]
> Envie **só uma** forma por vez. Misturar conta guest com token retorna `INVALID_AUTH`, e mandar um JWT dentro de `access_token` retorna `JWT_IN_ACCESS_TOKEN` — JWT vai em `jwt_token`.

> [!IMPORTANT]
> Senha e token vão na URL. **Não compartilhe o link** de uma requisição autenticada, porque quem tiver ele acessa a conta por essas rotas.

### **Resposta padrão**

Toda rota JSON segue o mesmo padrão: `success` e `result` no sucesso; `success: false`, `error`, `message` e `solution` no erro (veja a seção **Erros**).

Campos vazios são omitidos da resposta. Se um campo não veio, é porque o jogo não retornou valor para ele naquele perfil/conta.

---

## **Endpoints**

### **1. Status do serviço**

> **Versão do jogo, desenvolvedores e números gerais do serviço.**

```
GET /
```

**Resposta:**

```json
{
  "success": true,
  "result": {
    "ReleaseVersion": "OB56 - 1.135.4",
    "Developers": "@HubsGGx • @YoshGGx",
    "TelegramChannel": "https://t.me/M4niacNews",
    "ServiceStatus": {
      "DailyRequests": "3.157",
      "TotalRequests": "7.622.355",
      "AverageResponseTime": "833ms",
      "Uptime": "0 days • 0 hours • 31 minutes",
      "Status": "online"
    }
  }
}
```

---

### **2. Suas estatísticas**

> **Estatísticas das requisições feitas nesta sessão (cookie): total, sucesso, latência e últimas rotas chamadas.**

```
GET /GetMe?formatar=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `formatar` | `bool` | Não | Números e datas formatados |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "BotActive": true,
    "LastActivityAt": "19/12/2026 às 00:14:35",
    "LastRegion": "BR",
    "TotalCount": "12",
    "WindowCount": "3",
    "SecondsSinceLastActivity": "5",
    "RequestStats": {
      "TotalRequests": "12",
      "SuccessfulRequests": "11",
      "FailedRequests": "1",
      "SuccessRate": 91.67
    },
    "LatencyStats": {
      "LastPing": 120.5,
      "AveragePing": 98.2,
      "MinPing": 40.1,
      "MaxPing": 300.0,
      "LastResponseTime": 0.4,
      "AverageResponseTime": 0.35
    },
    "RecentActivity": {
      "LastRequest": "19/12/2026 às 00:14:35",
      "LastEndpoints": ["/GetPlayer • 0.4s • RESPONSE OK"]
    }
  }
}
```

| Campo | Descrição |
| --- | --- |
| `BotActive` | Se houve requisição sua no último minuto |
| `WindowCount` | Requisições suas no último minuto |
| `RequestStats` | Totais e taxa de sucesso da sessão |
| `LatencyStats` | Ping do servidor do jogo e tempo de resposta, em ms/s |
| `RecentActivity.LastEndpoints` | Últimas 3 rotas chamadas, com tempo e status |

---

### **3. Contas bot por região**

> **Quantas contas bot existem em cada região, quantas estão disponíveis e quantas caíram.**

```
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

| Campo | Descrição |
| --- | --- |
| `Accounts` | Lista em texto: o primeiro número é o limite de contas ativas da região, os seguintes são os UIDs das contas bot no pool |
| `TotalAccounts` | Total de contas cadastradas na região |
| `AvailableAccounts` | Contas disponíveis agora |
| `BannedAccounts` | Contas que já caíram |
| `ServerLink` | Servidor do jogo usado na região |

> [!NOTE]
> Só aparecem as regiões que têm conta cadastrada. Se uma região não está na lista, ela está indisponível no momento.

---

### **4. Perfil do jogador**

> **Perfil completo pelo UID: dados básicos, ranks, guilda, capitão, pet, social, inventário do visual e, com `images=true`, as imagens prontas do visual e do cartão.**

```
GET /GetPlayer?uid=9333120359&region=BR&images=true
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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
      "png": "https://apis.freefirelikes.com/clothes/MAC-jA1062dP.png",
      "jpg": "https://apis.freefirelikes.com/clothes/MAC-jA1062dP.jpg",
      "webp": "https://apis.freefirelikes.com/clothes/MAC-jA1062dP.webp"
    },
    "profileCard": {
      "png": "https://apis.freefirelikes.com/profileCard/MAC-6o1eGEO9.png",
      "jpg": "https://apis.freefirelikes.com/profileCard/MAC-6o1eGEO9.jpg",
      "webp": "https://apis.freefirelikes.com/profileCard/MAC-6o1eGEO9.webp"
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
      "brPointsRate": 0.0,
      "csPointsRate": 0.0,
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
    "petInfo": { "id": 1300000113, "level": 1, "exp": 0, "isSelected": true },
    "socialInfo": { "language": "LANGUAGEEN", "signature": "..." },
    "creditScoreInfo": { "creditScore": 100 },
    "inventory": {
      "characterId": 101000011,
      "characterName": "Moco",
      "characterImageOne": "https://apis.freefirelikes.com/GetOneDb?uid=101000011&format=jpg",
      "characterImageTwo": "https://apis.freefirelikes.com/GetTwoDb?uid=101000011&format=jpg",
      "clothes": [
        {
          "title": "Singlet (White)",
          "id": 203000001,
          "collection": "NONE",
          "rarity": "GREEN",
          "type": "Clothes",
          "ImageOne": "https://apis.freefirelikes.com/GetOneDb?uid=203000001&format=jpg",
          "ImageTwo": "https://apis.freefirelikes.com/GetTwoDb?uid=203000001&format=jpg"
        }
      ],
      "weaponSkinShows": [
        { "id": 907000001, "type": "Weapon Skin", "rarity": "PURPLE" }
      ]
    }
  }
}
```

**Blocos do `result`:**

| Bloco | Descrição |
| --- | --- |
| `clothesCard` | Links da imagem do visual (só com `images=true`) |
| `profileCard` | Links do cartão do jogador (só com `images=true`) |
| `basicInfo` | Nick, nível, EXP, região, ranks BR/CS, pontos, likes, banner, avatar, datas e `xpInfo` |
| `clanBasicInfo` | Guilda do jogador, quando ele tem uma |
| `captainBasicInfo` | Capitão da guilda, quando houver |
| `petInfo` | Pet equipado |
| `socialInfo` | Idioma, assinatura e tags sociais |
| `creditScoreInfo` | Pontuação de crédito da conta |
| `inventory` | Personagem, roupas equipadas e skins de arma em exibição |

**Campos calculados no `basicInfo`:**

| Campo | Descrição |
| --- | --- |
| `brPointsToNextRank` / `csPointsToNextRank` | Pontos que faltam para o próximo rank |
| `brPointsRate` / `csPointsRate` | Percentual do caminho até o próximo rank |
| `xpInfo` | EXP atual no nível, total do nível, quanto falta e percentual |
| `primeLevel` | Nível Prime, quando a conta tem |

> [!NOTE]
> Sem `images=true`, o `inventory` vem cru: `characterId` e as listas `clothes`/`weaponSkinShows` só com os IDs. Com `images=true`, cada item vem detalhado com nome, raridade, coleção e links de imagem.

> [!TIP]
> A resposta fica em cache por 60 segundos. Para forçar dados novos, use `forceRefresh=true`.

---

### **5. Buscar jogador pelo nick**

> **Busca contas pelo nome e devolve UID, nível, EXP, likes, banner, avatar e guilda de cada resultado.**

```
GET /SearchPlayer?query=hubs&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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

### **6. Buscar guilda pelo nome**

> **Busca guildas pelo nome: nível, slogan, capitão, membros, capacidade, pontos de atividade e requisitos.**

```
GET /SearchClan?query=hubs&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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

### **7. Detalhes da guilda**

> **Dados completos de uma guilda pelo ID: membros, online, pontos de atividade e requisitos de entrada.**

```
GET /GetClan?uid=1234567890&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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
    "ClanNoticeChangedAt": 1790633087,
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

### **8. Histórico de passes**

> **Todos os passes do jogador, do primeiro até o atual: nível alcançado em cada um e se ele tinha o passe elite.**

```
GET /history-passe?uid=9333120359&region=BR
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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
    "ClanName": "Hubs",
    "historyEpInfo": [
      {
        "PassEvent": 1,
        "PassLevel": 0,
        "hasElitePass": false,
        "PassNamePtBr": "Passe Booyah #1",
        "PassNameEn": "Booyah Pass #1"
      },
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

| Campo | Descrição |
| --- | --- |
| `PassEvent` | Número do passe |
| `PassLevel` | Nível alcançado naquele passe (`0` = não jogou) |
| `hasElitePass` | Se tinha o passe elite |
| `PassNamePtBr` / `PassNameEn` | Nome do passe em português e inglês |

---

### **9. Informações do item**

> **Nome, tipo, coleção, raridade e links de imagem de qualquer item pelo ID.**

```
GET /info-item?id=203000001
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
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
      "ImageOne": "https://apis.freefirelikes.com/GetOneDb?uid=203000001&format=jpg",
      "ImageTwo": "https://apis.freefirelikes.com/GetTwoDb?uid=203000001&format=jpg"
    },
    "classification": {
      "type": "CLOTHES",
      "collection": "NONE",
      "rarity": "GREEN"
    }
  }
}
```

| Campo | Descrição |
| --- | --- |
| `details.title` | Nome do item no banco 1 |
| `details.titleTwo` | Nome do item no banco 2, quando existe |
| `details.iconName` | Nome interno do ícone |
| `details.ImageOne` / `ImageTwo` | Imagem do item em cada banco |
| `classification` | Tipo, coleção e raridade |

---

### **10. Imagens de item**

> **A imagem do item direto, no formato que você pedir. São dois bancos de imagens independentes: se um não tiver o item, tente o outro.**

```
GET /items/203000001.png
GET /GetOneDb?uid=203000001&format=png
GET /GetTwoDb?uid=203000001&format=webp
```

| Rota | Descrição |
| --- | --- |
| `/items/<id>.png` | PNG direto do item (banco 1). `/image/<id>.png` redireciona para cá |
| `/GetOneDb` | Imagem do banco 1, no formato pedido |
| `/GetTwoDb` | Imagem do banco 2, no formato pedido |

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `uid` ou `id` | `string` | Sim | ID do item |
| `format` ou `formato` | `string` | Não | `jpg` (padrão), `jpeg`, `png`, `webp`, `bmp`, `gif` ou `tiff` |

> [!NOTE]
> Banner é servido do nosso banco de templates. Se o banner ainda não estiver cadastrado, a resposta é o erro `BANNER_NOTFOUND`.

---

### **11. Imagem do visual e cartão do jogador**

> **As imagens geradas pelo `/GetPlayer?images=true`: o visual completo do personagem com cada peça destacada, e o cartão com avatar, banner, nick, guilda e nível.**

```
GET /clothes/MAC-jA1062dP.png
GET /profileCard/MAC-6o1eGEO9.png
```

- O link vem pronto no `/GetPlayer` com `images=true`, nos formatos `png`, `jpg` e `webp`. É só trocar a extensão.
- O código tem o formato **`MAC-XXXXXXXX`** (8 letras/números depois do `MAC-`).
- O link vale por **7 dias**. Expirou, chame o `/GetPlayer` de novo para gerar outro.

> [!IMPORTANT]
> Essas imagens só existem a partir de um `/GetPlayer` com `images=true`. Não dá para montar o link na mão: sem o registro gerado, a resposta é `CLOTHES_NOTFOUND` ou `PROFILE_NOTFOUND`.

---

### **12. Carteira da conta**

> **Moedas, diamantes, diamantes Gop, total de recargas e nível pago.**

```
GET /GetWallet?uid=123456789&password=SENHA
GET /GetWallet?access_token=ACCESS123
GET /GetWallet?jwt_token=eyJ...
```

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

### **13. Histórico de logins**

> **Últimos logins da conta: data, aparelho, arquitetura e memória.**

```
GET /GetHistoryLogin?access_token=ACCESS123
```

**Resposta:**

```json
{
  "success": true,
  "result": {
    "AccountID": "987654321",
    "AccountName": "Teste",
    "AccountRegion": "BR",
    "AccountPlatform": "Guest",
    "LoginsCount": 2,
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

### **14. Duo Dinâmico**

> **Parceiro de Duo Dinâmico da conta: nome, nível do duo, pontuação e dias ativos. `/DynamicDuo` é o mesmo endpoint.**

```
GET /GetDynamicDuo?access_token=ACCESS123
```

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

### **15. Lista de amigos**

> **Todos os amigos da conta, com nome, nível e região.**

```
GET /GetFriendList?access_token=ACCESS123
```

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

### **16. Ações de amizade**

> **Enviar, remover, aceitar e recusar amizade. O `id` é o ID da conta do outro jogador no jogo.**

```
GET /AddingFriend?id=123456789&access_token=ACCESS123
GET /RemoveFriend?id=123456789&access_token=ACCESS123
GET /AcceptFriend?id=123456789&access_token=ACCESS123
GET /RejectFriend?id=123456789&access_token=ACCESS123
```

| Rota | O que faz |
| --- | --- |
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

Erros comuns: `FRIEND_ALREADY` (já são amigos), `FRIEND_NOT_FRIEND` (não são amigos), `FRIEND_NO_REQUEST` (não há pedido pendente desse jogador), `FRIEND_SELF` (tentou na própria conta).

---

### **17. Entrar e sair de guilda**

> **Pede para entrar numa guilda ou sai dela, usando a conta autenticada.**

```
GET /ClanJoin?clan=1234567890&access_token=ACCESS123
GET /ClanQuit?clan=1234567890&access_token=ACCESS123
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `clan` | `string` | Sim | ID da guilda |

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
> Se a guilda tiver aprovação manual, o `/ClanJoin` envia o pedido e a entrada depende do capitão aprovar. Erros comuns: `CLAN_OTHER_CLAN` (já está em outra guilda), `CLAN_FULL` (guilda cheia), `CLAN_REQUIREMENTS` (não cumpre nível/rank mínimo), `CLAN_COOLDOWN` (precisa esperar para trocar de guilda) e `CLAN_NOT_MEMBER` (tentou sair de guilda que não é a sua).

---

### **18. Gerar token**

> **Gera ou converte o token da conta a partir de uma fonte: access token, conta guest, JWT ou EAT. Devolve JWT, access token, open ID e os prazos.**

```
GET /GetToken?access_token=ACCESS123
GET /GetToken?uid=123456789&password=SENHA
GET /GetToken?jwt_token=eyJ...
GET /GetToken?eat=https://...eat=...
```

| Parâmetro | Descrição |
| --- | --- |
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
      "releaseVersion": "OB56 - 1.135.4",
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
      "expiresJwtInSeconds": 86400,
      "generatedAccessAt": 1790633087,
      "expiresAccessTokenAt": 1791227887
    }
  }
}
```

| Campo | Descrição |
| --- | --- |
| `source` | Fonte usada: `access_token`, `uid_password`, `jwt` ou `eat` |
| `account` | ID, nick, versão, plataforma, região e dados de emulador |
| `TokensInfo` | Tokens gerados. `refreshToken` só vem da conta guest |
| `TimesInfo` | Geração e expiração de cada token |

---

### **19. Revogar token**

> **Desloga e revoga um access token. Depois disso ele não funciona mais.**

```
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

Token já inválido ou revogado retorna `REVOKE_INVALID_TOKEN`. Aceita `formatar=true` para a data formatada.

---

### **20. Inventário da conta**

> **Todos os itens que a conta possui, agrupados por tipo. Com `images=true`, cada item vem com nome, raridade, coleção e imagem.**

```
GET /GetInventory?access_token=ACCESS123&images=true
```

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
        "ImageOne": "https://apis.freefirelikes.com/GetOneDb?uid=203000001&format=jpg",
        "ImageTwo": "https://apis.freefirelikes.com/GetTwoDb?uid=203000001&format=jpg"
      }
    ]
  }
}
```

> [!NOTE]
> Sem `images=true`, a resposta é leve: `items` vem só com os IDs e as categorias contam pelo tipo conhecido.

---

### **21. Visual equipado**

> **O que a conta está usando agora: personagem e cada peça do visual, por slot.**

```
GET /GetOutfit?access_token=ACCESS123&images=true
```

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

Os slots do visual são: `head`, `shoe`, `bottom`, `top` e `facepaint`. `character` e `outfitDetails` só vêm com `images=true`.

---

### **22. Trocar o visual e equipamentos**

> **Troca peça do visual, personagem, emote, skin de arma, avatar e mochila da conta autenticada. A conta precisa ter o item.**

```
GET /ChangeOutfit?slot=top&NewId=203000001&access_token=ACCESS123
GET /ChangeCharacter?NewCharacterId=101000011&access_token=ACCESS123
GET /EquipEmote?NewEmote=909000001&access_token=ACCESS123
GET /EquipWeaponSkin?NewWeapon=907000001&access_token=ACCESS123
GET /ChangeAvatar?NewAvatar=902000001&access_token=ACCESS123
GET /EquipBackpack?Id=905000001&access_token=ACCESS123
```

| Rota | Parâmetro | Descrição |
| --- | --- | --- |
| `/ChangeOutfit` | `slot` + `NewId` | Slot (`head`, `shoe`, `bottom`, `top`, `facepaint`) e ID da nova peça. `CharId` é opcional, para forçar o personagem |
| `/ChangeCharacter` | `NewCharacterId` | ID do novo personagem. O visual atual é mantido |
| `/EquipEmote` | `NewEmote` | ID do emote |
| `/EquipWeaponSkin` | `NewWeapon` | ID da skin de arma |
| `/ChangeAvatar` | `NewAvatar` | ID do avatar |
| `/EquipBackpack` | `Id` | ID da skin de mochila |

Os parâmetros aceitam apelidos: `new_id`/`id` no lugar de `NewId`, `char_id`/`character_id` no lugar de `CharId`, e `id` no lugar de `NewCharacterId`, `NewEmote`, `NewWeapon` e `NewAvatar`.

**Resposta do `/ChangeOutfit`:**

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

As outras rotas respondem no mesmo padrão, com o campo do que foi equipado: `newCharacterId` (mais `petId` e `outfitPreserved`), `newEmote`, `newWeapon`, `newAvatar` ou `newBackpack`.

Erros comuns: `INVALID_SLOT`, `OUTFIT_ALREADY_SET` (já está equipado), `OUTFIT_REJECTED`, `CHARACTER_REJECTED`, `EMOTE_REJECTED`, `WEAPON_REJECTED`, `AVATAR_REJECTED` e `BACKPACK_REJECTED` — geralmente porque a conta não tem o item.

---

### **23. Enviar conta para análise**

> **Envia a conta autenticada para análise no servidor do jogo.**

```
GET /GetSuspect?access_token=ACCESS123&time=perm
```

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `time` | `string` | Não | Duração da análise. Hoje só `perm` está disponível |

**Resposta:**

```json
{
  "success": true,
  "result": {
    "nickname": "Teste",
    "accountId": "987654321",
    "region": "BR",
    "version": "OB56 - 1.135.4",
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

**Parâmetros e validação**

| Código | Quando acontece |
| --- | --- |
| `MISSING_PARAMETERS` | Faltou um parâmetro obrigatório |
| `INVALID_UID` | UID não é um número positivo |
| `INVALID_REGION` | Região inválida ou não suportada |
| `INVALID_CLAN` | ID da guilda inválido |
| `INVALID_ITEM` | ID do item inválido |
| `INVALID_FORMAT` | Formato de imagem não suportado |
| `INVALID_QUERY` | Busca vazia ou com mais de 64 caracteres |
| `INVALID_FRIEND` | ID do amigo inválido |
| `INVALID_SLOT` | Slot do visual inválido |
| `INVALID_DURATION` | Duração inválida no `/GetSuspect` |
| `METHOD_INVALID` | Método HTTP errado, use `GET` |

**Autenticação e token**

| Código | Quando acontece |
| --- | --- |
| `MISSING_AUTH` | Nenhuma autenticação foi enviada |
| `INCOMPLETE_AUTH` | Conta guest incompleta, envie `uid` e `password` |
| `INVALID_AUTH` | Mais de uma forma de autenticação ao mesmo tempo |
| `JWT_IN_ACCESS_TOKEN` | JWT enviado em `access_token`, use `jwt_token` |
| `AUTH_FAILED` | A conta não autenticou |
| `MAJORLOGIN_FAILED` | O jogo recusou o login da conta |
| `MAJORLOGIN_ERROR` | Conta banida ou inexistente |
| `INVALID_TOKEN` | Não deu para ler os dados do token |
| `TOKEN_EXPIRED` | Token expirado, gere um novo |
| `INSPECTOKEN_ERROR` | Não deu para inspecionar o access token |
| `EAT_CONVERT` | Não deu para converter o token EAT |
| `TOKEN_SOURCE_MISSING` | Nenhuma fonte enviada no `/GetToken` |
| `TOKEN_SOURCE_CONFLICT` | Mais de uma fonte enviada no `/GetToken` |
| `JWT_UNREADABLE` | Não deu para ler o JWT |
| `REVOKE_FAILED` | Não deu para revogar o access token |
| `REVOKE_INVALID_TOKEN` | Access token já inválido, expirado ou revogado |

**Consulta pública**

| Código | Quando acontece |
| --- | --- |
| `PLAYER_NOTFOUND` | Jogador não encontrado na região |
| `CLAN_NOTFOUND` | Guilda não encontrada |
| `SEARCH_NO_PLAYERS` | Nenhum jogador com esse nick na região |
| `SEARCH_NO_CLANS` | Nenhuma guilda com esse nome na região |
| `SEARCH_FAILED` | A busca não completou |
| `CLAN_INFO` | Não deu para buscar os detalhes da guilda |
| `ITEM_NOTFOUND` | Item não encontrado |
| `ITEM_IMAGE` | Imagem do item não encontrada |
| `ITEM_UNAVAILABLE` | Item ainda não disponível |
| `BANNER_NOTFOUND` | Banner ainda não cadastrado |
| `ACCOUNTS_EMPTY` | Sem contas bot disponíveis na região |
| `TOKEN_UNAVAILABLE` | Sem token válido para a região no momento |
| `REGION_UNAVAILABLE` | Região indisponível no momento |
| `RATE_LIMITED` | Muitas requisições para a região, espere um pouco |
| `NETWORK_ERROR` | Não conseguiu alcançar o servidor do jogo |

**Imagens geradas**

| Código | Quando acontece |
| --- | --- |
| `CLOTHES_NOTFOUND` | Imagem do visual não encontrada ou expirada |
| `CLOTHES_RENDER` | Não deu para gerar a imagem do visual |
| `CLOTHES_UNAVAILABLE` | Visual indisponível para esse jogador |
| `CLOTHES_IMAGE` | Link do visual inválido |
| `PROFILE_NOTFOUND` | Cartão não encontrado ou expirado |
| `PROFILE_RENDER` | Não deu para gerar o cartão |
| `PROFILE_UNAVAILABLE` | Cartão indisponível para esse jogador |
| `PROFILE_IMAGE` | Link do cartão inválido |
| `CHARACTER_UNAVAILABLE` | Personagem ainda sem template de imagem |

**Amigos e guilda**

| Código | Quando acontece |
| --- | --- |
| `FRIEND_SELF` | Tentou a ação na própria conta |
| `FRIEND_ALREADY` | Já são amigos |
| `FRIEND_NOT_FRIEND` | Não são amigos |
| `FRIEND_NO_REQUEST` | Não há pedido pendente desse jogador |
| `FRIEND_LIST_FULL` | Lista de amigos cheia |
| `FRIEND_REJECTED` | O jogo recusou a ação de amizade |
| `FRIEND_LIST_FAILED` | Não deu para ler a lista de amigos |
| `CLAN_COOLDOWN` | Precisa esperar para trocar de guilda |
| `CLAN_OTHER_CLAN` | A conta já está em outra guilda |
| `CLAN_NOT_MEMBER` | A conta não é membro dessa guilda |
| `CLAN_FULL` | Guilda sem vagas |
| `CLAN_REQUIREMENTS` | Não cumpre o nível/rank mínimo da guilda |
| `CLAN_REJECTED` | O jogo recusou a ação na guilda |
| `CLAN_ACTION` | A ação na guilda falhou por restrição do jogo |

**Conta, inventário e visual**

| Código | Quando acontece |
| --- | --- |
| `WALLET_FAILED` | Não deu para ler a carteira |
| `WALLET_NOT_FOUND` | Nenhuma carteira retornada para a conta |
| `HISTORY_NOT_FOUND` | Nenhum histórico de login retornado |
| `HISTORY_FAILED` | Não deu para ler o histórico de login |
| `DUO_NOT_FOUND` | A conta não tem Duo Dinâmico |
| `DUO_FAILED` | Não deu para ler o Duo Dinâmico |
| `INVENTORY_FAILED` | Não deu para ler o inventário |
| `INVENTORY_EMPTY` | Nenhum item retornado para a conta |
| `OUTFIT_FAILED` | Não deu para ler o visual atual |
| `OUTFIT_NOT_FOUND` | Nenhum visual retornado para a conta |
| `OUTFIT_REJECTED` | O jogo recusou a troca de visual |
| `OUTFIT_ALREADY_SET` | Item já equipado nesse slot |
| `OUTFIT_NO_CHARACTER` | Nenhum personagem encontrado, envie `CharId` |
| `CHARACTER_REJECTED` | O jogo recusou a troca de personagem |
| `EMOTE_REJECTED` | O jogo recusou o emote |
| `WEAPON_REJECTED` | O jogo recusou a skin de arma |
| `AVATAR_REJECTED` | O jogo recusou o avatar |
| `BACKPACK_REJECTED` | O jogo recusou a skin de mochila |
| `PAYLOAD_FAILED` | Não deu para enviar a conta para análise |

---

## **Regras e observações**

> **Resumindo: consulta pública é livre, rota da conta pede uma autenticação só, e campo que não veio é campo que o jogo não retornou.**

- **Tudo é `GET`** - parâmetros sempre na query string.
- **Cache curto nas consultas** - perfil, busca e passes ficam 60 segundos em cache, detalhes da guilda 30 segundos. No `/GetPlayer`, `forceRefresh=true` fura o cache.
- **Links de imagem expiram** - `clothes` e `profileCard` valem 7 dias. Expirou, gere de novo pelo `/GetPlayer?images=true`.
- **Região importa** - perfil, busca e guilda são por região. UID certo na região errada retorna não encontrado.
- **Rate limit é do jogo** - se a região tomar limite, a resposta é `RATE_LIMITED`. Espere um pouco e tente de novo.
- **Não compartilhe link autenticado** - senha e token vão na URL das rotas da conta.

---

## **Exemplo completo em JavaScript**

**Buscar pelo nick, pegar o perfil e mostrar a imagem do visual**

```js
const BASE = "https://apis.freefirelikes.com";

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

// 3. Mostra a imagem do visual e o cartão
document.querySelector("#visual").src = player.result.clothesCard.png;
document.querySelector("#cartao").src = player.result.profileCard.png;
```

---

> **apis.freefirelikes.com - perfil, busca, guilda, itens e imagens de Free Fire em JSON, numa requisição só.**
