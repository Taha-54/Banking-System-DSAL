# NexBank — C++ Banking System with HTML/CSS/JS UI

## How to Run

1. Open `BankingSystem.sln` in **Visual Studio 2019/2022**
2. Set build to **x64 · Debug** (or Release)
3. Press **F5** (Run)
4. The app starts a local HTTP server on **port 8080**
5. Your browser opens automatically at `http://localhost:8080`

---

## Architecture

```
BankingSystem/
├── BankingSystem.sln          ← Open this in Visual Studio
└── BankingSystem/
    ├── main.cpp               ← HTTP server + route handlers
    ├── Account.h              ← Abstract base + SavingsAccount + CurrentAccount
    ├── BankManager.h          ← vector<Account*>, file I/O, XOR cipher
    ├── HttpServer.h           ← Lightweight Winsock2 HTTP server
    └── web/
        └── index.html         ← Full UI (HTML + CSS + JavaScript)
```

---

## Concepts Implemented

| Concept | Where |
|---|---|
| Abstract base class `Account` | `Account.h` |
| Polymorphism (virtual deposit/withdraw) | `SavingsAccount`, `CurrentAccount` |
| `vector<Account*>` with dynamic alloc | `BankManager.h` |
| Bitwise permissions (OR/AND/NOT) | `Account.h` — `grantPermission`, `canWithdraw` etc |
| File handling with XOR cipher | `BankManager::saveToFile / loadFromFile` |
| `double monthlyTotals[12]` array | `Account::getMonthlySummary` |
| Transaction bit-encoding `[4bit type][28bit amount]` | `Account.h` — `encodeTransaction / decodeTransaction` |
| Destructor + memory cleanup | `BankManager::~BankManager` |
| Transfer, interest, overdraft | `Account::transferTo`, `SavingsAccount::applyInterest` |

---

## Permission System

```cpp
#define PERM_WITHDRAW  (1u << 0)   // = 1
#define PERM_DEPOSIT   (1u << 1)   // = 2
#define PERM_TRANSFER  (1u << 2)   // = 4
#define PERM_VIP       (1u << 3)   // = 8

// Grant:  permissions |= PERM_DEPOSIT;
// Check:  if (permissions & PERM_WITHDRAW) { ... }
// Revoke: permissions &= ~PERM_TRANSFER;
```

Standard account: `1 | 2 | 4 = 7`  
VIP account: `1 | 2 | 4 | 8 = 15`

---

## Transaction Encoding

```cpp
// Encode: [4-bit type][28-bit cents]
unsigned int encoded = (type << 28) | (cents & 0x0FFFFFFF);

// Decode:
unsigned int type  = (encoded >> 28) & 0xF;
unsigned int cents = encoded & 0x0FFFFFFF;
```

Types: `1 = Deposit`, `2 = Withdrawal`, `3 = Transfer`

---

## Data File

Accounts are saved to `accounts.dat` next to the `.exe`.  
The file is XOR-encrypted with key `0xAB`.

---

## Requirements

- Visual Studio 2019 or 2022
- Windows SDK (Winsock2)
- C++17
