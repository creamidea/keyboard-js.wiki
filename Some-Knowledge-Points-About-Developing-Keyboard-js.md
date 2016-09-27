### Some Website:
[javascript multiple keys pressed at once](http://stackoverflow.com/questions/5203407/javascript-multiple-keys-pressed-at-once/12444641#12444641)

[preventDefault vs. stopPropagation vs. stopImmediatePropagation](https://codeplanet.io/preventdefault-vs-stoppropagation-vs-stopimmediatepropagation/)

[前端工程师手册/单例模式](https://leohxj.gitbooks.io/front-end-database/content/javascript-design-pattern/singleton.html)

[shichuan/javascript-patterns](https://github.com/shichuan/javascript-patterns/blob/master/design-patterns/singleton.html)

[The Singleton Pattern](https://addyosmani.com/resources/essentialjsdesignpatterns/book/#singletonpatternjavascript)

[JavaScript Madness: Keyboard Events](http://unixpapa.com/js/key.html)

### Q&&A
Q: how to click link below a higher z-index div?

A: `pointer-events: none`

[Reference](http://stackoverflow.com/a/6740272/1925954)

Q: how to detecting focus of a browser window?

A: 
```js
function onBlur() {
	document.body.className = 'blurred';
};
function onFocus(){
	document.body.className = 'focused';
};

if (/*@cc_on!@*/false) { // check for Internet Explorer
	document.onfocusin = onFocus;
	document.onfocusout = onBlur;
} else {
	window.onfocus = onFocus;
	window.onblur = onBlur;
}
```

[Reference](http://www.thefutureoftheweb.com/blog/detect-browser-window-focus)

Q: Difference between document.addEventListener and window.addEventListener?

A: The `document `and `window `are different objects and they have some different events.

[Reference](http://stackoverflow.com/a/12045503/1925954)

Q: How to trigger an event after using event.preventDefault() ?

A: You can `trigger `or `dispatchEvent `again (You can see [Creating and triggering events](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Creating_and_triggering_events)). Or you can judge it before `preventDefault `

[Reference](http://stackoverflow.com/questions/7610871/how-to-trigger-an-event-after-using-event-preventdefault)