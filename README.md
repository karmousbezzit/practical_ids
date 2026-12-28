# Practical IDs

Specification, version 0.08 (draft)

A format for IDs that people can read, copy and type without mistakes, and that programs can't mix up. A support case, for example, gets an ID such as `CA_8RF3K`: `CA` says that it is a case, and `8RF3K` which one.

## What an ID is

An ID (identifier) is a short text that stands for exactly one thing, so that people and programs can point to it without describing it. "Case CA_8RF3K" is quicker and safer than "the message about the arrow, from Monday".

Practical IDs are a format for the IDs of any system. They are made so that **people** can see, copy, type, search for and read them out without mistakes, and so that **programs** can't mix up what they stand for. An ID that only programs meet today gains from the second part, and is ready for the day a person meets it.

| Good for | Examples |
|---|---|
| Things people ask about | support cases, orders, invoices, bookings, parcels |
| Things people label or look for | devices, rooms, samples, documents, tickets |
| Things only programs handle | sessions, jobs, records; more signs are allowed here, see [changing the sets](#changing-the-sets) |

| Not for | Use instead |
|---|---|
| Passwords, access codes, secret links | a long random secret |

## Why another format

Most systems use a number or a piece of text as an ID, or one of the known formats such as UUID. Each does part of the job, and each has limits that people or programs run into:

| Limit | For example | Practical IDs |
|---|---|---|
| Too long to read out or type | UUID: 36 characters | 8 characters, wherever there is a counter |
| Signs that are easily confused | `1` and `7` in nearly all of them | leave out both signs of such a pair |
| Doesn't say what it stands for, so a case can be taken for a customer | a number, UUID, ULID, Nano ID | start with the kind, such as `CA` for a case |
| Upper and lower case are different IDs | text in most programs, Nano ID, Sqids | treat both as the same ID |
| A double click takes only a part | `INV-1042`, UUID, and Nano ID when it has a dash | have no dash, space or dot |
| The width changes as the count grows | a number, text, Sqids | keep the same width from the first to the last |
| Can contain an offensive word | most of them | skip such IDs |
| Means something that can change | a name, an email address | mean nothing but the kind |
| Shows when or how many were made | a number, a date with a number, ULID, TypeID | can be shuffled or random |

The most harmful limit is the one nobody sees: **a plain number or text can be passed where another kind of ID belongs, and the program goes on with the wrong thing.** Whoever prevents this by wrapping the number in a type of its own has already made a custom ID type. Practical IDs are the specification of such a type, with the answers to the other limits included.

They have a price: the short ones need a counter. The appendix has [the full comparison](#appendix-comparison-with-other-ids).

## The rules

### What it looks like

| # | Rule | Why |
|---|---|---|
| 1 | **Only letters and digits,** `A` to `Z` and `0` to `9`. The underscore of rule 6 is there for reading only. | Digits alone give few values, so IDs get long. Letters and digits together give far more in the same length. Special characters are hard to type, to name and to remember, and many have a meaning in links, file names or programs. |
| 2 | **No signs that are easily confused.** When two are, both are left out. See [the signs](#the-signs). | The reader doesn't know the format. Leaving out only the `1` would not help someone who sees a `7` and writes a `1`. |
| 3 | **The first two signs say what kind of thing it is:** `CA` for a case, `CU` for a customer. The first is always a letter. See [kinds](#kinds). | A case can't be taken for a customer, by people or by programs. A leading digit would cause trouble: it can jump to the other side of the ID in Arabic or Hebrew text, and spreadsheets read `8E3` as 8000. |
| 4 | **Upper and lower case are the same ID,** and both are easy to read. Capitals are the normal form for storing and comparing. | Nobody can hear the case of a letter, phones change it on their own, and some systems ignore it. |
| 5 | **A double click selects all of it.** So no dash, space or dot. | IDs are copied more often than typed. In `CA-8RF3K` a double click takes only one part, and the rest gets lost. |
| 6 | **An underscore follows the kind,** as in `CA_8RF3K`. Long IDs have more of them, between equal groups, see [writing](#writing). It is never part of the value: `CA8RF3K` is the same ID. | The kind stands apart and is easy to see, and long IDs read better in groups. An underscore usually survives a double click. As it doesn't count, it can't be forgotten or misplaced. |
| 7 | **All IDs of a kind have the same width,** from the first to the last. See [making them](#making-them). | A missing sign is noticed, lists line up, and an ID never turns out longer than the space planned for it. |
| 8 | **No blocked words.** See [blocked words](#blocked-words). | An ID that insults its reader is rare, but remembered. |

### What it means

| # | Rule | Why |
|---|---|---|
| 9 | **No meaning that can change:** no status, date, place, person or category. The kind is the only exception. | A bug report can turn out to be an idea, and a customer can move, but an ID can't change. Keep these beside the ID, where they can be corrected. A case never becomes a customer, so the kind is safe. |
| 10 | **Unique by design, not by luck:** two things never share an ID. See [making them](#making-them). | A design that can't produce the same ID twice needs no check, no second try and no plan for the day it happens. Random IDs are the one exception, only for systems without a counter, and only when they are long. |
| 11 | **Never changed and never used again,** even when what it stood for is gone. | It lives on in emails, notes and links, which must not start pointing to something else. |
| 12 | **It doesn't tell how many there are,** where that matters. | From a plain count, anyone with two IDs can work out how many orders or cases there were in between. |
| 13 | **Not a secret.** Knowing an ID must not open or allow anything. | IDs are made to be shown and shared, and short ones can be guessed. |

### In code

| # | Rule | Why |
|---|---|---|
| 14 | **An ID is never plain text in code.** Each kind has its own type, and the text is hidden inside it. See [in code](#in-code-1). | Plain text can be passed to the wrong place, cut, or changed, and nobody notices until much later. |

## The signs

There are two sets:

- **Strict** is the default. It also leaves out letters that sound alike, for IDs that people read out.
- **Relaxed** allows those letters, and allows IDs that look like dates. It suits IDs that are mostly copied.

| Sign | Strict | Relaxed | Why not, or what to know |
|---|---|---|---|
| `0` | **no** | **no** | Looks like `O` |
| `1` | **no** | **no** | Looks like `I`, `7` and a small `L` |
| `2` | **no** | **no** | Looks like `Z` |
| `3` | yes | yes |  |
| `4` | yes | yes |  |
| `5` | **no** | **no** | Looks like `S` when small or blurred, as in a poor screenshot, and is the same on simple digital displays |
| `6` | yes | yes |  |
| `7` | **no** | **no** | Looks like `1` |
| `8` | yes | yes | Can look like `B`, but is rarely mistaken for it |
| `9` | yes | yes |  |
| `A` | yes | yes |  |
| `B` | **no** | yes | Sounds like `P` and `D` on the phone, and can look like `8` |
| `C` | yes | yes |  |
| `D` | **no** | yes | Sounds like `T` and `B` on the phone |
| `E` | yes | yes |  |
| `F` | yes | yes |  |
| `G` | yes | yes |  |
| `H` | yes | yes |  |
| `I` | **no** | **no** | Looks like `1` and a small `L` |
| `J` | yes | yes |  |
| `K` | yes | yes |  |
| `L` | **no** | **no** | In lower case, looks like `1` and `I` |
| `M` | yes | yes | Sounds like `N` on the phone, but `N` is left out of strict, so a reader who writes `N` is told |
| `N` | **no** | yes | Sounds like `M` on the phone |
| `O` | **no** | **no** | Looks like `0` |
| `P` | **no** | yes | Sounds like `B` and `T` on the phone |
| `Q` | yes | yes |  |
| `R` | yes | yes |  |
| `S` | **no** | **no** | Looks like `5` when small or blurred |
| `T` | **no** | yes | Sounds like `D` and `P` on the phone |
| `U` | yes | yes |  |
| `V` | yes | yes |  |
| `W` | yes | yes |  |
| `X` | yes | yes |  |
| `Y` | yes | yes |  |
| `Z` | **no** | **no** | Looks like `2` |
| `_` | for reading only | for reading only | Follows the kind and may part long IDs into groups. Never part of the value, like the dots in a Gmail address: with or without it, it is the same ID. So it isn't counted below. The only special character allowed, because a double click usually selects across it, unlike a dash, space or dot |
| **Total** | **21** | **26** | |

- **Strict (21):** `3 4 6 8 9 A C E F G H J K M Q R U V W X Y`
- **Relaxed (26):** `3 4 6 8 9 A B C D E F G H J K M N P Q R T U V W X Y`

**Look alike:** `1`/`l`, `0`/`O`, `2`/`Z` and `1`/`7` made up more than half of the errors in a Bell Laboratories study, as cited in [Misidentification of Alphanumeric Symbols](https://psqh.com/analysis/misidentification-of-alphanumeric-symbols).

**Sound alike:** the letters left out of strict are mixed up in many languages. Of `M` and `N`, strict keeps `M`, so that random IDs fit in four equal groups (see [random](#3-random)): a reader who hears `M` and writes `N` is told that `N` is never part of an ID. `M` rather than `N`, because `N` would let far more offensive words into IDs. Others rhyme in one language only, such as `C`, `E`, `G` and `V` in English, and leaving them all out would make IDs longer for everyone. For these, do as aviation does and say a word for each letter, from the [spelling alphabet](https://en.wikipedia.org/wiki/NATO_phonetic_alphabet) or any other: "C as in Charlie".

**Dates:** some spreadsheets turn a short ID such as `DEC4` into 4 December, and the ID is lost. In strict, an ID that is a month's short English name followed only by digits is skipped.

### Changing the sets

- A system may leave more signs out of either set, for example letters that its readers mix up. It writes down which.
- The signs left out of both sets may only be used for IDs that people never meet, and the system says so. Be careful with this: IDs that were meant for programs only tend to end up in logs, error messages and screenshots.
- **Choose once.** The set decides which ID a number gets. If it changes in a running system, a new ID could equal an old one. A later change needs a new width.

## Kinds

A system that has cases, customers and invoices has three kinds of things. The first two signs of an ID say which kind it is: a letter, then a letter or a digit.

**One list for the whole system** gives them out, and nothing else may:

| Signs | Kind | |
|---|---|---|
| `CA` | Case | |
| `CU` | Customer | |
| `FX` | Fax | retired |

- **Two kinds never have the same signs.** If they do, it is an error, found before the program runs or when it starts.
- **Retired signs stay in the list** and are never given out again, because the old IDs live on.
- **Several programs of one system share the same list.**
- The signs are not translated.

**How many:** 336 kinds in strict, 546 in relaxed. This is enough for nearly every system. One that grows past it can split into parts with a list each, or give new kinds three signs, as long as no kind is the beginning of another one. Existing IDs stay as they are.

## In code

| Rule | What it means |
|---|---|
| **One type for each kind** | `CaseId` and `CustomerId` can't be swapped, or compared with each other. |
| **Made from the list of kinds** | A developer can't make a type with signs of their own choice. |
| **A type knows only itself** | Given another kind's ID, `CaseId` says "this is not a case ID". It doesn't know what else it could be. |
| **The text is hidden inside** | Nothing outside the type can read, cut or build it. Everything that works on the text belongs to the type. |
| **Two ways in** | *Make* a new ID, or *read* one from text. Reading checks everything and gives an ID or an error, never something half valid. |
| **One way out** | *Write* it as text, for a screen, a file or the network. |
| **Text only at the edges** | Text becomes an ID as soon as it comes in, and an ID becomes text only when it leaves. |

```
CaseId.read("ca8rf3k")     gives the case CA_8RF3K
CaseId.read("CU_8RF3K")    error: this is not a case ID
close_case("CA_8RF3K")     refused: this needs a CaseId, not text
```

In languages that check types before running, such as Rust or Swift, the last line must not compile. In others, such as JavaScript or Python, the function must refuse it when it runs.

### Reading

1. Remove spaces around the text, and all underscores.
2. Turn it into capitals.
3. Refuse it if the first signs are not this kind's, if a sign is outside the set, or if the width is wrong. Say which, so that the person can look again.

### Writing

In capitals: the kind, an underscore, then the signs. With more than 10 signs after the kind, the signs are parted into the fewest equal groups of 4 to 7, with an underscore between them. So such a width must split that way: 12, 14, 15 or 16 work, 11 and 13 don't.

`CA_8RF3K`, `CA_8RF3K3A`, `CA_8RF3K3_AHXRG4`, `CA_K3K8E89_GWX46KA_F6HHWR9_HAJ9V6J`

## Making them

There are three ways. Each kind uses one of them, chosen at the start and for good:

| Way | The next ID | Needs | Others can see | Can repeat | Signs after the kind |
|---|---|---|---|---|---|
| **1. In order** (default) | follows the last one | a counter | the order and the count | never | 5 or more |
| **2. Shuffled** | looks random | a counter and a key | nothing | never | 5 or more |
| **3. Random** | is random | nothing | nothing | as unlikely as a UUID, or less | 28 |

**Which one:** with a place that all makers of IDs can reach, take 1, or 2 if the order should stay hidden. Without one, take 3.

### The counter

Ways 1 and 2 need a counter that never gives the same number twice, even when many ask at the same moment. Its first number is 1. Don't build the locking yourself, use what is there:

| Counter in | Who does the locking | Good for |
|---|---|---|
| A database | the database | most systems, as the things themselves are usually stored there |
| A file | the operating system, when the program asks for a lock | programs on one computer |

With a file:

- **Lock, read, add one, save, unlock,** and only then give out the ID. If the program stops in between, the operating system releases the lock, and at worst a number is skipped.
- **Every program that uses the file must ask for the lock.** On many systems it doesn't stop a program that doesn't ask.
- **Keep it on the computer's own disk.** Locks on network drives and synced folders can't be relied on.

When the counter can't be reached, the thing is kept without an ID and gets one as soon as possible. It never gets a makeshift one.

### 1. In order

An ID is a number, written with more digits than ten. Their order is `3 4 6 8 9`, then the letters from `A` to `Y`, so `3` stands for zero and `4` for one. A program can always get the number back from the ID.

Counting starts at the first number that fills the width by itself, as 10000 does for five ordinary digits. So the counter's number 1 gives that number, 2 the one after it, and so on. For the kind `CA`, in strict:

| Counter | Number | ID |
|---|---|---|
| 1 | 194,481 | `CA_43333` |
| 2 | 194,482 | `CA_43334` |
| 22 | 194,502 | `CA_43343` |
| 1,000,001 | 1,194,481 | `CA_C6YK4` |

How many IDs each kind can have:

| Signs after the kind | Strict | Relaxed |
|---|---|---|
| 4 | 185,220 | 439,400 |
| 5 | 3.89 million | 11.4 million |
| 6 | 81.7 million | 297 million |
| 7 | 1.72 billion | 7.72 billion |
| 8 | 36.0 billion | 201 billion |

Choose a width that will last for the whole life of the system, with plenty to spare. When all are used, making another is an error: it never starts over.

### 2. Shuffled

From IDs in order, anyone who has two of them can work out how many there were in between. Where that matters, shuffle them.

It works like a deck of cards that has one card for each possible ID. The deck is shuffled once and then dealt from the top: the order looks random, but no card can come twice. Nobody has to store the deck. A key defines the shuffle, and a calculation tells which card is at place 1, 2, 3 and so on. This is known as format-preserving encryption.

- Use a proven method, not one of your own.

**Exactly how,** so that every program gives the same ID for the same number and key:

| | |
|---|---|
| Method | FF1, from [NIST SP 800-38G](https://csrc.nist.gov/pubs/sp/800/38/g/final), with AES |
| Key | 32 bytes (AES-256), from a secure random source, written as 64 hex digits |
| Digits | the signs of the set, in the order of [the signs](#the-signs) table: `3` is 0, `4` is 1, and so on. The radix is 21 in strict, 26 in relaxed |
| Tweak | the signs of the kind, as ASCII bytes: `CA` is `43 41` |
| Input | the counter's number minus 1, written with as many digits as the width, with leading `3`s |
| Output | the signs after the kind |

NIST's [revision of it](https://csrc.nist.gov/pubs/sp/800/38/g/r1/2pd) asks for at least a million possible values, so shuffled IDs have 5 signs or more after the kind. As any sign may come first, a kind has a few more shuffled IDs than IDs in order: 4.08 million with 5 signs in strict, 11.9 million in relaxed.
- The key must never change. With another key, an ID could come twice.
- Whoever has the key can work out the count, and nothing more.

### 3. Random

Random IDs can repeat, and short ones do so much sooner than people expect. So the width is fixed and may not be made smaller: 28 signs after the kind, in four groups of 7, in both sets. Both have more possible values than a random UUID.

`CA_K3K8E89_GWX46KA_F6HHWR9_HAJ9V6J`

This is shorter than a UUID, says what it is, and one double click selects all of it. Take the signs from the system's secure random source.

Random is not advised where a counter can be reached: it isn't deterministic, which makes a system harder to test and repeat, and the IDs are too long to read out.

### Keep the ID

Store the ID with the thing it belongs to. Don't work it out again from the number later: a longer block list could give a different one.

## Blocked words

IDs that contain a word from the [block lists](blocklists) are not given out. **All lists are on by default,** because an ID often travels further than the language of the system that made it. A system can add words, leave out a language or turn them off.

- **Languages:** there is one list for each language. They can't be complete, and corrections by speakers are welcome.
- **Digits that stand for letters:** before comparing, `3` is read as `E`, `4` as `A` and `8` as `B`, in the ID and in the blocked words alike. Underscores are removed first.
- **When one is found,** in the whole ID with its kind, it is skipped: its counter's number is used up and the next one is taken, or a random ID is drawn again. The same holds for IDs that look like dates in strict. With 5 signs after the kind this happens to between one in 100 and one in 400 for most kinds, and more often to a kind whose signs begin a blocked word. It leaves gaps that do no harm.
- **Only when making an ID.** An existing ID stays valid when the lists grow, and reading an ID never looks at them.

## Examples

Every implementation must give the answers in [`examples.json`](examples.json): reading texts, and making the ID for a counter's number in each way, with blocked ones skipped.

For the kind `CA`, with 5 signs after it:

| Text | Valid in strict? | |
|---|---|---|
| `CA_8RF3K` | yes |  |
| `ca_8rf3k` | yes | the same ID, in lower case |
| `CA8RF3K` | yes | the same ID, without the underscore |
| `CA_8RF3N` | only in relaxed | `N` is not in strict |
| `CU_8RF3K` | no | starts with `CU`, so it is not a case ID |
| `CA-8RF3K` | no | has a dash |
| `CA_1RF3K` | no | has a `1` |
| `CA_8RF3` | no | one sign is missing |

## Appendix: comparison with other IDs

![good](marks/good.svg) good &nbsp; ![partly](marks/partly.svg) partly &nbsp; ![limit](marks/limit.svg) a limit

### Everyday IDs

| | Practical ID | Number (integer, counting up) | Text (string) chosen by people | Prefix and number | Date and number |
|---|---|---|---|---|---|
| **Example** | `CA_8RF3K` | `1042` | `blue-arrow`, `dana@example.com` | `INV-1042` | `20261228-003` |
| **Can't be mixed up in code** | ![good](marks/good.svg) yes, each kind has its own type | ![limit](marks/limit.svg) no, a number is accepted wherever a number is | ![limit](marks/limit.svg) no, any text is accepted | ![limit](marks/limit.svg) no, usually plain text | ![limit](marks/limit.svg) no, usually plain text |
| **Says what it is** | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) sometimes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no |
| **Characters** | ![good](marks/good.svg) 8 | ![partly](marks/partly.svg) grows | ![limit](marks/limit.svg) any | ![partly](marks/partly.svg) grows | ![partly](marks/partly.svg) 12 here |
| **Same width** | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) until the day's numbers run out |
| **Without lookalikes** | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no: `1` `7` | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no: `1` `7` |
| **Case doesn't matter** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) not in most programs | ![limit](marks/limit.svg) not in most programs | ![good](marks/good.svg) yes |
| **One double click** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) not with a dash, dot or space | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no |
| **Starts with a letter** | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) sometimes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no |
| **No meaning that can change** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no, names and addresses change | ![good](marks/good.svg) yes | ![partly](marks/partly.svg) the date can turn out wrong |
| **Skips offensive words** | ![good](marks/good.svg) yes | ![good](marks/good.svg) not needed | ![limit](marks/limit.svg) no | ![good](marks/good.svg) not needed | ![good](marks/good.svg) not needed |
| **Hides count and time** | ![partly](marks/partly.svg) only when shuffled | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no |
| **Never repeats** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no, each one must be checked | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes |
| **Works without a counter** | ![limit](marks/limit.svg) no, but see the random one below | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no |

**Isn't a plain number enough when only programs use it?** No. A program accepts the number of a customer where it needs the number of a case, and nobody notices until the wrong thing is changed or deleted. The way out is to give each kind of number its own type, and that is already a custom ID type. Practical IDs are the specification of such a type, with the other benefits included. The number isn't lost: an ID made in order is a number, written differently.

### Known formats

Long examples are broken into lines here only to fit the table.

| | Practical ID | Practical ID, random | [UUID](https://www.rfc-editor.org/rfc/rfc9562) (random, v4) | [ULID](https://github.com/ulid/spec) | [Nano ID](https://github.com/ai/nanoid) | [TypeID](https://github.com/jetify-com/typeid) | [Sqids](https://sqids.org/faq) |
|---|---|---|---|---|---|---|---|
| **Example** | `CA_8RF3K` | `CA_K3K8E89_`<br>`GWX46KA_`<br>`F6HHWR9_HAJ9V6J` | `9b2f61c4-7d1e-`<br>`4a50-8c37-`<br>`5e0a1b7d92f6` | `01JG7Z5K3QW8R`<br>`1V0XN4T2M6BYC` | `V1StGXR8_Z5`<br>`jdHi6B-myT` | `case_01jg7z5k3qw`<br>`8r1v0xn4t2m6byc` | `86Rf07` |
| **Can't be mixed up in code** | ![good](marks/good.svg) yes, each kind has its own type | ![good](marks/good.svg) yes, each kind has its own type | ![limit](marks/limit.svg) no, one type for all kinds | ![limit](marks/limit.svg) no, one type for all kinds | ![limit](marks/limit.svg) no, plain text | ![partly](marks/partly.svg) yes, where the library supports it | ![limit](marks/limit.svg) no, plain text |
| **Says what it is** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no |
| **Characters** | ![good](marks/good.svg) 8 | ![limit](marks/limit.svg) 34, or 30 without underscores | ![limit](marks/limit.svg) 36 | ![partly](marks/partly.svg) 26 | ![partly](marks/partly.svg) 21 | ![limit](marks/limit.svg) 26, plus the kind | ![partly](marks/partly.svg) grows |
| **Same width** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes, within a kind | ![limit](marks/limit.svg) no, only a smallest width |
| **Without lookalikes** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no: `1` `7` | ![partly](marks/partly.svg) partly: no `I` `L` `O` | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) partly: no `I` `L` `O` | ![limit](marks/limit.svg) no |
| **Case doesn't matter** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) always lower case | ![limit](marks/limit.svg) no |
| **One double click** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) not when it has a dash | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes |
| **Starts with a letter** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![partly](marks/partly.svg) sometimes | ![limit](marks/limit.svg) no | ![partly](marks/partly.svg) sometimes | ![good](marks/good.svg) yes, with a kind | ![partly](marks/partly.svg) sometimes |
| **Skips offensive words** | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes |
| **Hides count and time** | ![partly](marks/partly.svg) only when shuffled | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no, shows the time | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no, shows the time | ![limit](marks/limit.svg) no, can be turned back into the number |
| **Never repeats** | ![good](marks/good.svg) yes | ![partly](marks/partly.svg) very unlikely to | ![partly](marks/partly.svg) very unlikely to | ![partly](marks/partly.svg) very unlikely to | ![partly](marks/partly.svg) very unlikely to | ![partly](marks/partly.svg) very unlikely to | ![good](marks/good.svg) yes, if its numbers don't |
| **Works without a counter** | ![limit](marks/limit.svg) no | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![good](marks/good.svg) yes | ![limit](marks/limit.svg) no |

This shows each format as it comes. Some can be changed: Nano ID and Sqids, for example, accept another set of signs.

**When another one fits better:** where IDs must be made without a counter and sort by time, use TypeID or ULID. Where a system or standard asks for a UUID, use that.

**Also related:** [Crockford's Base32](https://www.crockford.com/base32) ignores case and leaves out some lookalikes, and ULID and TypeID use its signs. [Stripe](https://dev.to/stripe/designing-apis-for-humans-object-ids-3o5a) puts the kind in front of its IDs, for the same reasons as here.

## Implementations

| Language | Library |
|---|---|
| JavaScript | [practical_ids_js](https://github.com/karmousbezzit/practical_ids_js) |
| Rust | [practical_ids_rust](https://github.com/karmousbezzit/practical_ids_rust) |

Each one must pass [`examples.json`](examples.json).

## Licence

© 2026 Houssem Lamti. You may use, change and share this specification under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see [`LICENSE`](LICENSE). Please credit it like this, and say if you changed it:

> Practical IDs by Houssem Lamti, https://github.com/karmousbezzit/practical_ids, CC BY 4.0

The IDs that you make with it are yours and need no credit. If your system uses Practical IDs, a link to this page is welcome.

The word lists in [`blocklists`](blocklists) come from other collections and keep [their own licences](blocklists/README.md#where-the-words-come-from).
