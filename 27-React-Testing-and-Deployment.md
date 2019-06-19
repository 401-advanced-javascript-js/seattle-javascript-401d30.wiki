# React Testing and Deployment

##### npm install

`npm i enzyme enzyme-adapter-react-16 node-sass react-test-renderer`

## Enzyme

A JavaScript Testing utility for React that makes it easier to test React Components' output. Can also manipulate, traverse, and in some ways simulate runtime given the output.



API mimicks jQuery's API for DOM manipulation and traversal.

  

### Static Rendering API

Use enzyme's `render` function to generate HTML from your React tree, and analyze the resulting HTML structure.



`render` returns a wrapper very similar to the other rendereers in enzyme, `mount` and `shallow`; however, `render` uses a third party HTML parsing and traversal library **Cheerio**. [Cheerio API Docs](https://github.com/cheeriojs/cheerio#api)



```jsx
import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });
  
  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });

  it('renders a div', () => {
    const wrapper = render(<div className="myClass" />);
    expect(wrapper.html()).to.contain('div');
  });

  it('can pass in context', () => {
    function SimpleComponent(props, context) {
      const { name } = context;
      return <div>{name}</div>;
    }
    SimpleComponent.contextTypes = {
      name: PropTypes.string,
    };

    const context = { name: 'foo' };
    const wrapper = render(<SimpleComponent />, { context });
    expect(wrapper.text()).to.equal('foo');
  });
});
```



### Shallow Rendering API

Useful to constrain yourself to testing a component as a unit, and to ensure that your tests arent't indirectly asserting on behavior of child components.



As of Enzyme v3, the `shallow` API does call React lifecycle methods such as `componentDidMount` and `componentDidUpdate`.



```jsx
import { shallow } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });

  it('renders an `.icon-star`', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
  });

  it('renders children when passed in', () => {
    const wrapper = shallow((
      <MyComponent>
        <div className="unique" />
      </MyComponent>
    ));
    expect(wrapper.contains(<div className="unique" />)).to.equal(true);
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = shallow(<Foo onButtonClick={onButtonClick} />);
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});
```



### Full Rendering API ( `mount(...)` )

Full DOM rendering is ideal for use cases where you have componenets that may interact with DOM APIs or need to test components that are wrapped in higher order components.



Requires that a full DOM API be available at the global scope. Meaning that it must be run in an environment that at least "looks like" a browser environment. If you do not want to run your tests inside of a browser, the recommended approach to using `mount` is to depend on a library called **jsdom** which is essentially a headless browser implemented completely in JS.



NOTE: unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that the tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use `.unmount()` or something similar as cleanup.



```jsx
import { mount } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });

  it('allows us to set props', () => {
    const wrapper = mount(<Foo bar="baz" />);
    expect(wrapper.props().bar).to.equal('baz');
    wrapper.setProps({ bar: 'foo' });
    expect(wrapper.props().bar).to.equal('foo');
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = mount((
      <Foo onButtonClick={onButtonClick} />
    ));
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});
```

































