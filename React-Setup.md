On day 5 of our project we were told to use an API for our backend and use react as our frontend. React is installed in the following way-

In your Gemfile add 'gem 'react-rails'' and install the gem.

In your terminal run the following command - rails g react:install

Then create your React component file with a .jsx extension and save it under app/assets/javascripts/components. In that file add the following-

var HelloMessage = React.createClass({
  render: function() {
    return (
      <h1>Hello {this.props.name}!</h1>
    )
  }
});

Finally, add the following in your view file-

<%= react_component('HelloMessage', name: 'John') %>

 