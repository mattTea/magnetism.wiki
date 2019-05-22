We initially built our front-end in such a way that we were sending data source and next url as props from our pages to the card template that renders our pages.

Like so:
```
<CardTemplate thisSection={this.props.location.pathname + "/"} nextSection="/content" dataSource={"/api" + this.props.location.pathname}/>
```

This uses props sent to the page from index.js using the BrowserRouter import - it was never very clear how this worked and it broke our tests because these props were not available in the pages because we don't send them from index.js when we render there.

To fix this we used window.location in our pages to get the current path instead, this means the app works as expected and we no longer have the need to send paths as props from pages.

We now create the links for each card like this:
```
const thisURL = window.location.pathname
const appendURL = thisURL.includes('subtopic')? '/' + item.id + '/resources' : '/' + item.id + '/subtopics'
const finalURL = thisURL + appendURL
<a href={ finalURL }>
```

Instead of like this:
```
<a href={ this.props.thisSection + item.id + this.props.nextSection }>
```

