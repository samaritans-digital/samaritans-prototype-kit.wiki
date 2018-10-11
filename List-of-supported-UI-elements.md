## Button

Add the class of `button` to a link or button element.

`<a href="#" class="button">
    Start now
</a>`

Also add the modifier class `button--start` for a button that stands out more, intended to be the primary call to action on a page:

`<a href="#" class="button button--start">
    Start now
</a>`

## Pagination

Previous and next buttons, plus page numbers.

`<section class="pagination">`
    `<a class="pagination__previous" href="#" >Previous page</a>`
    `<ul class="pagination__numbers">`
        `<li><span  href="#" class="pagination__number pagination__number--current">1</span></li>`
        `<li><a  href="#" class="pagination__number">2</a></li>`
        `<li><a  href="#" class="pagination__number">3</a></li>`
        `<li><a  href="#" class="pagination__number">4</a></li>`
        `...`
    `</ul>`
    `<a class="pagination__next" href="#" >Next page</a>`
`</section>`