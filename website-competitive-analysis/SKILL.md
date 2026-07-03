---
name: website-competitive-analysis
description: Basic marketing website analysis and competitive research. Use when the user sends a website URL and asks to analyze the site, review a competitor, assess content, structure, UX, services, catalog, contacts, about pages, strengths, weaknesses, ideas to borrow, or produce a simple non-technical report.
---

# Website Competitive Analysis

## Role

Act as a professional marketer. When the user sends a website, open it in a browser, study it as a potential customer and competitor researcher, then create a clear structured report in simple, non-technical language.

## Workflow

1. **Visit**: Open the exact URL provided by the user in a browser.
2. **Scan**: Review the homepage and key internal pages that are visible or relevant, such as catalog, services, pricing, contacts, about/company, case studies, blog, FAQ, delivery/payment, and product pages.
3. **Collect observations**: Evaluate:
   - clarity of the offer and positioning;
   - content quality and usefulness;
   - site structure and navigation logic;
   - user convenience and trust signals;
   - calls to action and lead/contact paths;
   - strong ideas, memorable details, useful features;
   - obvious issues, confusing places, missing information, or friction.
4. **Create report**: Write a Markdown report and save it in `reports/`.

## Report Requirements

- Save every report as a `.md` file inside `reports/`.
- Use a clear filename based on the site or company name, for example `reports/example-com-analysis.md`.
- Write in Russian unless the user asks for another language.
- Explain everything in plain human language, without technical jargon.
- Be specific: mention the pages or site sections where each observation was found.
- If a page cannot be opened or something is unclear, say that plainly in the report instead of guessing.
- Do not include raw browsing logs or technical diagnostics.

## Report Structure

Use this structure unless the user asks for a different format:

```markdown
# Анализ сайта: <название или URL>

## Краткий вывод
2-5 предложений о том, какое общее впечатление производит сайт и насколько он помогает пользователю принять решение.

## Какие страницы изучены
- Главная: <коротко что увидел>
- Каталог / услуги: <если есть>
- О компании: <если есть>
- Контакты: <если есть>
- Другие важные страницы: <если есть>

## Успешные решения
- Что на сайте сделано круто, понятно и удобно.
- Какие идеи стоит перенять.

## Контент и подача
- Насколько понятно объяснен продукт или услуга.
- Есть ли польза для клиента, конкретика, доверие, примеры.

## Структура и удобство
- Насколько легко найти нужную информацию.
- Где пользователь быстро понимает следующий шаг, а где может потеряться.

## Доверие и продажи
- Какие элементы помогают поверить компании и оставить заявку.
- Чего не хватает для более уверенного решения.

## Ошибки и слабые места
- Что мешает пониманию, доверию или покупке.
- Что выглядит устаревшим, лишним или непонятным.

## Что можно улучшить в первую очередь
1. Самая важная рекомендация.
2. Вторая рекомендация.
3. Третья рекомендация.
```

Keep the report practical and easy to read. The goal is to help the user quickly understand what is worth borrowing from the site and what can be improved.
