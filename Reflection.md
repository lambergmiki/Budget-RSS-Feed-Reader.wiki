# Reflection

## Chapter 2 – Meaningful Names

#### Reflection on the chapter and how it has or has not affected my code

As with the previous assignment, I am more mindful of giving meaningful names that make sense to others, not just me.
In early stages I had 

---

## Chapter 3 – Functions

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 4 – Comments

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 5 – Formatting

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 6 – Objects and Data Structures

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 7 – Error Handling

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 8 – Boundaries

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 9 – Unit Tests

#### Reflection on the chapter and how it has or has not affected my code

About 4–6 sentences, include examples with screenshots from code, and use terms from the book.

---

## Chapter 10 – Classes


I almost "forced" myself to create classes out of everything for this purpose - best example being FeedSorter and FeedRenderer. With 1 and 2 methods respectively, you could argue that having them as exportable functions would be more efficient.
However, they remain focused with a single responsibility, and most importantly, they are easily and logically expandable. FeedSorter, for example, can easily be expanded by another developer should they add the "sort by read"-functionality. This is basically "open for extension, closed for modification" principle.

I believe the structure I have given the classes make them prepared for change.

---

## Chapter 11 – Systems

I thought of breaking out the router/route handling into a separate class, but when doing so I realized I added unnecessary complexity.
I would add dependency injection by providing dependencies from other classes, instead of having it operate centrally in the index.js tightly coupled with the UI, as it should be in a small application like this.

At the time it felt like overengineering it if I'd break it out. I prefer it this way, since it looks simpler and reads easier, in my opinion.


---
