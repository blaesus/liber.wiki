## 1. Overview of Latin

### An (non-technical) background story

Latin was the language used by people living in Latium (roughly present-day Lazio in Italy, containing where Rome would be) around three thousand years ago. The founders of the city of Rome used it, and the expansion of Rome brought this language to every place where Rome ruled.

There was probably a distinction between spoken Latin (known as Vulgar Latin) and written Latin. The spoken Latin has little written record, but is the ancestor of present-day French, Italian, Spanish, Portuguese, and other "Romance" languages.

Even after the Roman Empire lost control of Gaul, the Iberian peninsula, and the Italian peninsula itself, (written) Latin remained a common language among the educated across Europe, including where Romans never ruled, such as the German land.

Hence, Latin accumulated an immense and diverse literature: in this one language, Julius Caesar described his conquest of Gaul, Thomas More imagined an ideal republic, Ramon Llull devised a general procedure that takes any logical question and generates the correct answer (as a tool to defeat Islamic arguments, of course), Francis Bacon uttered his famous "Knowledge is power" (`scientia potestas est`), and Isaac Newton formulated his system of forces.

By 1800s, Latin has largely been replaced by standardized national languages of nation states. As for status, at the moment Latin is somewhat similar to Lisp, after the AI winters and before Clojure: it is revered; sometimes schools force students to learn it; and people sometimes use it for toy projects; most new work, however, is done with "modern" languages.

Latin do have active serious users today: conferences are held where Latin is the language ([2013](https://www.youtube.com/watch?v=U5G9gQdtSyY)); the first two Harry Potter books have Latin translations ([Harrius Potter et Philosophi Lapis](https://www.amazon.com/Harrius-Potter-Philosophi-Lapis-Philosophers/dp/1582348251) and [Harrius Potter et Camera Secretorum](https://www.amazon.com/Harrius-Potter-Secretorum-Chamber-Secrets/dp/159990067X)); there is even a movie entirely in Latin ([Imperator](https://www.youtube.com/watch?v=RRTh3qqZLkQ)).

### How Latin words are combined

In programming languages, the relationship between tokens is defined with syntax (order of tokens and independent special markers like brackets etc.). For example, we know that `a(b, c)` means applying function `a` with first parameter `b` and second parameter `c`, because that is how they are ordered (`a` then `b` then `c`). If I had written `b(a, c)`, the relationship would have been totally different.

In Latin, the relationship between words (tokens) are mostly defined by changing forms of the words. It is as if every word carries meta information about their role:

```
// Demostrating Latin-like morphology in a Python-ish programming language

a = Function(lambda x, y: x - y)
b = Parameter(value = 10, order = 0)
c = Parameter(value = 3, order = 1)

expressionA = (a, b, c)
expressionB = (b, a, c)

eval(expressionA) == 7
eval(expressionB) == 7 
```

The form-changing is called inflection, and thus Latin is an inflected language.

This relationship-marking mechanism is not perfect, though; ambiguity could arise and sometimes you need order of tokens to deduce the relationship.

The study of how tokens change form is called morphology. The term "grammar" traditionally cover both "syntax" and "morphology".

English used to be a highly inflected language like Latin, but modern English has lost most of its inflections and is closer to highly analytic languages like Chinese rather than Latin.

### What is to learn in a language 

To learn a programming language, you learn about:
I. its grammar (which is really just syntax, such as keywords, reserved symbols, etc.),
II. the standard library (IO, Maths, etc.),
III. idioms and perhaps trending frameworks.

To learn Latin, you learn about:
I. its grammar (which is syntax, like conjunctions and prepositions, plus morphology),
II. the vocabulary,
III. idioms and perhaps classic works.

## 2. Getting started

Let's start with greeting each other in Latin.

```
Salvē    // Hello to one person
Salvēte  // Hello to multiple people
```

### Grammar

`salvē` is actually a verb, its dictionary form is `salveō`, which means "be well". `salvē` is the second-person singular imperative, i.e. 'be well, thou'. When greeting multiple people, the second-person plural imperative formed by adding `-te` to the singular: `salvēte`, i.e., "be well, y'all".

### Spelling

Romans don't use "lower-case" letters, so they would have written "SALVE" and "SALVETE". Also they don't use letter `J` (an extension of `I`) and `W` (an extension of `u`, i.e. "double-u"). Therefore, "Julius Caesar" would have been "IULIUS CAESAR".

The little horizontal bar above `e` is called a macron, which is also a modern addition. It marks that the `e` sound is to be lengthened. Macrons are common in materials for beginners, but most readings don't have them.

### Pronunciation

Programming languages don't dictate how you (the human) read a program aloud. Likewise, many people who learn Latin don't learn to speak it either, because only very few people can converse in Latin today.

I'll leave an over-simplified outline of the Latin pronunciation, in case you're interested. Wikipedia has a [ detailed entry](https://en.wikipedia.org/wiki/Latin_spelling_and_pronunciation) on Latin pronunciation.

I. Latin letters and sounds have nearly perfect one-to-one relationship.
After all, the Latin alphabet was designed for Latin.

II. Most letters also can be pronounced like in English, with some notable exceptions:
- `v` sounds like `w` in English, so `Salve` is "sal-weh";
- `c` is always a "k" sound, so `Caesar` is `kai-sar`, like the German word "Kaiser";
- `r` is a trill, which English doesn't have.

III. Stress of a word follows the penultimate rule: if the penultimate syllable is long (a long vow or ending in consonant), it is the stress; otherwise, stress the syllable before it:

```
Salvē:     'Sal-ve
Salvēte:    Sal-'vē-te
Iūlius:    'Iū-li-us
Britannia:  Bri-'tan-nia
America:    A-'me-ri-ca
```

If this seems too complex, follow your instinct, which is usually correct.

## 2. Symbols

Latin symbols (or "words") can play different "roles". These roles are traditionally called "parts of speech". Fundamentally, there are two parts of speech: nominatives and verbs.

Inflections of symbols can be thought as member variables of a symbol.

Comma (`,`) in property list means exclusive or. Exactly one value from the list can be chosen.

## Nominatives

Nominatives include two sub-types: nouns (also called substantial nominative) and adjectives (also called adjective nominative). They are put under one umbrella because they exhibit similar behaviour; in addition if an adjective modifies a noun, the properties of the adjective and noun must align.

A base nominative has three properties:
```
case: nominative, accusative, genitive, ablative, dative, vocative, locative
gender: masculine, feminine, neutral // generally immutable
number: singular, plural
```

##### Case

Case is the grammatical relationship between this symbol with other symbols.

- nominative refers to the "subject" / "doer" (**I** like the dog);
- accusative refers to the "object" / "taker" (The dog likes **me**);
- genitive refers to the "owner" (This is the dog **of me**), but also attribute (This is a dog **of England**);
- ablative is a amalgam of several meaning, including **from a place**, **at a place** and **with a tool**;
- dative refers to the "receiver" (I gave a dog **to him**);
- vocative is used to specify target of audience ("Even you, **Brutus**?");
- locative is used to specify location (like ablative), but its use is rare.

##### Gender

*Gender*, or "genus" in Latin, means "kind" or "type", which can be masculine, feminine, or neutral. Every noun has a gender, which is generally immutable. For entities with biological gender, its grammatical gender most likely align, but not always: sailors, overwhelmingly male in ancient and modern times, are "nautae" (feminine). 

Gender of nouns without meaningful "gender" obeys no particular rules: `aqua` (water) is feminine, while `fōns` (fountain) and `fluvius` (river) are masculine. 

For adjectives, their gender is mutable and changes with the noun they modify.

##### Number

Number specifies whether one is talking about one entity or multiple entities. It is same concept in English, as in *(a) bird* vs. *birds*.

### Nouns

A noun extends base nominative with additional "person" property:
```
case: nominative, accusative, genitive, ablative, dative, vocative, locative
gender: masculine, feminine, neutral
number: singular, plural
person: third
```

##### Person

Person refers to whether one is talking about speaker (first person), the one spoken to (second person), or something or somebody else (third person). Nouns are always third-person. This is used to match verbs (see later).

English follows the same rule: My life **is** for Aiur. (Not my life **am** for Aiur, even if the life belongs to the speaker).

### Adjectives

An adjective extends base nominative, with additional "grade" property:
```
case:  nominative, accusative, genitive, ablative, dative, vocative, locative
gender: masculine, feminine, neutral
number: singular, plural
grade:  positive, comparative, superlative
```

##### Grade

Grade expresses comparative quality of an adjective. It is the same concept as in English: high, higher, highest.

### Constraints on adjective modifier

If an adjective "modifies" a noun (as in "happy girl", where "happy" modifies "girl"), all three properties in base nominative (case, gender, number) must be identical for the two symbols, otherwise it's a grammatical error.

For example:

(Vocabulary: `laeta` - happy, `puella` - girl, `cantat` - sings)

```
// Example of a valid expression:
Laeta puella cantat. // "happy girl sings"
                     // Both laeta and puella are nominative in case, feminine in gender, singular in number

// Example of errors:
laetam puella cantat.  // laetus is accusative, while puella is nominative
Laetae puella cantat.  // laeta is plural, while puella is singular
Laetus puella cantat.  // laetus is masculine, while puella is feminine

```

This can be used to link nouns to their modifiers even if word order is random:

```
// "(a) happy girl love (a) boy 
Laeta puella amat puerum.

// Still "a happy girl love a boy"
Laeta puerum amat puella.

/*
Because laeta (happy) is feminine-nomative and puella (girl) is also feminine-nomative.
puerum (boy) is masculine-accusative, which laeta, a feminine-nomative, cannot modify.
*/

```

## Verb

A verb has six properties:

```
mode: indicative, imperative, conjunctive
voice: active, passive
tense: present, past, future
aspect: imperfect, perfect
person: first, second, third
```