
---
layout: default
title: Library
permalink: /library/
tags: library read_list
---

# My Reading Library

A collection of books I've read for enjoyment and learning.

<div class="library-controls">
    <button id="sort-default" class="active" onclick="sortLibrary('default')">
        Sort by Date
    </button>
    <button id="sort-rating" onclick="sortLibrary('rating')">
        Sort by Rating
    </button>
    <button id="sort-title" onclick="sortLibrary('title')">
        Sort by Title
    </button>
</div>

<section id="library-section" class="library-grid">

    {% assign books = site.data.reading_history %}

    {% for book in books %}

        {% assign review_path = "reading/reviews/" | append: book.edition_id_ol | append: ".md" %}
        {% assign review_page = site.pages | where: "path", review_path | first %}

        <article class="book-card"
                 data-rating="{{ book.rating }}"
                 data-title="{{ book.title | downcase }}"
                 data-original-order="{{ forloop.index }}">

            <a class="book-openlibrary-link"
               href="{% if book.work_id_ol != '' %}https://openlibrary.org/works/{{ book.work_id_ol }}{% else %}https://openlibrary.org/isbn/{{ book.isbn }}{% endif %}"
               target="_blank"
               rel="noopener noreferrer">

                <div class="book-cover-container">
                    <img
                        class="book-cover"
                        src="{{ book.cover | relative_url }}"
                        alt="Cover of {{ book.title }}"
                        loading="lazy"
                        onerror="this.onerror=null; this.src='{{ "/images/placeholder-book-cover.png" | relative_url }}';"
                    >
                </div>

                <div class="book-info">
                    <h3>{{ book.title }}</h3>
                    <p class="book-author">{{ book.author }}</p>
                    <p class="book-rating">{{ book.rating }} / 5</p>
                </div>
            </a>

            {% if review_page %}
                <a class="book-review-link"
                   href="{{ review_page.url | relative_url }}">
                    Read my review
                </a>
            {% endif %}

        </article>

    {% endfor %}

</section>

<script>
function sortLibrary(criteria) {
    const section = document.getElementById('library-section');
    const items = Array.from(section.children);

    items.sort((a, b) => {

        if (criteria === 'rating') {
            const ratingA = parseFloat(a.dataset.rating);
            const ratingB = parseFloat(b.dataset.rating);

            if (ratingA !== ratingB) {
                return ratingB - ratingA;
            }
        }

        else if (criteria === 'title') {
            return a.dataset.title.localeCompare(b.dataset.title);
        }

        const orderA = parseInt(a.dataset.originalOrder);
        const orderB = parseInt(b.dataset.originalOrder);

        return orderA - orderB;
    });

    items.forEach(item => section.appendChild(item));

    document.querySelectorAll('.library-controls button')
        .forEach(button => button.classList.remove('active'));

    document.getElementById(
        criteria === 'default' ? 'sort-default' : `sort-${criteria}`
    ).classList.add('active');
}
</script>
