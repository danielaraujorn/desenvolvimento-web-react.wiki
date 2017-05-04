npm i --save material-ui react-tap-event-plugin
***
O material-ui pede para usar o react-tap-event-plugin e instanciar o injectTapEventPlugin, que serve como uma alternativa para substituir o onClick com o toque em telas touch.   
**no app.js:**

```import injectTapEventPlugin from 'react-tap-event-plugin'
injectTapEventPlugin()
import MuiThemeProvider from 'material-ui/styles/MuiThemeProvider'

class App extends Component {
  render() {
    return (
      <div className="App">
        <MuiThemeProvider>
          <componentecriado />
        </MuiThemeProvider>
      </div>
    );
  }
}

sdfsdfsd