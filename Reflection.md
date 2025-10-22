# Reflection

## Chapter 2 – Meaningful Names

#### Reflection on the chapter and how it has or has not affected my code

As with the previous assignment, I am more mindful (maybe not at first, but ultimately!) of giving meaningful names that make sense to others, not just me.
In early stages I had a core function called `getContentFromBackend` which makes a fetch request towards the backend, which in turn makes a request towards the URL to respond with the actual feed. While it made perfect sense for me, I understand a more meaningful (intention-revealing name) and less misleading*  name like the final name `handleUrlSubmit` is way easier to interpret: it handles the URL submission by the user, and the method itself invokes `fetchFeed(url)` which clearly tells it is fetching a feed with the URL submitted as a parameter.

* no getter is invoked, despite the `get` in the name, and what is `content`, is it not a feed?
<img width="713" height="478" alt="Screenshot from 2025-10-22 06-05-31" src="https://github.com/user-attachments/assets/a2da1ff6-3a30-4626-80ce-f87a0385c012" />
<img width="747" height="347" alt="image" src="https://github.com/user-attachments/assets/81d85fe1-424a-43f0-83b3-4bf6ed6855fd" />


---

## Chapter 3 – Functions

#### Reflection on the chapter and how it has or has not affected my code

As a natural process I still write big functions, usually in one place rather than modularized. However, once I get to refactoring and structuring my code, I now think...
* they can and should to be smaller than the first version of themselves
* **must be single responsibility if possible**...
* ... to not include any side effects and have one level of abstraction

Here is an excellent example where I break the single responsibility and side effect rules - I modify the actual response data, I don't just fetch. However, the simplicity of the solution justified the means, I believe.
<img width="844" height="476" alt="image" src="https://github.com/user-attachments/assets/2359bbed-ad95-4de5-93e5-a08724f92007" />

And here is instead a function which does exactly what it should do, I believe.
<img width="616" height="292" alt="image" src="https://github.com/user-attachments/assets/aec971e0-2fda-4741-b037-7bc036d5b885" />


---

## Chapter 4 – Comments

#### Reflection on the chapter and how it has or has not affected my code

I disagree with the author on this chapter, specifically because I don't feel like comments should always be a last resort.
Many times I can think that the code is obvious to me, which is perhaps exactly why it should be commented too, because it forces me to explain it to the other person in English rather than code.

I guess this can also lead to redundant comments, and sure, they might not be useful for small functions, but I'd rather have more explanations than necessary, than not having necessary explanations.

_Surely the comments are helpful here?_
<img width="836" height="464" alt="image" src="https://github.com/user-attachments/assets/9bbf5ad3-f5c8-4261-9c3c-ed6b44ec01fe" />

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

<img width="660" height="334" alt="image" src="https://github.com/user-attachments/assets/7b5568ae-f710-4856-83af-ace775add915" />
<img width="1283" height="786" alt="image" src="https://github.com/user-attachments/assets/81ae4b37-09be-45d2-b529-787c5cfc5bcb" />


---

## Chapter 11 – Systems

I thought of breaking out the router/route handling into a separate class, but when doing so I realized I added unnecessary complexity.
I would add dependency injection by providing dependencies from other classes, instead of having it operate centrally in the index.js tightly coupled with the UI, as it should be in a small application like this.

At the time it felt like overengineering it if I'd break it out. I prefer it this way, since it looks simpler and reads easier, in my opinion.

<img width="513" height="343" alt="image" src="https://github.com/user-attachments/assets/fb3c22f5-11de-4db3-88e9-f761c68ffb57" />

---
