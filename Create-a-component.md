## Creating a transition-block/transition-component
We have added 2 templates for the seng-generator, **transition-block** and **transition-component**. The _transition-block_ is a replacer for the **block-component** in Muban and the _transition-component_ is a replacer for the regular **component** in Muban, but they both share the **mubanTransitionMixin**. By default the _transition-block_ will render a `data-scroll-component` attribute on the element which the [scroll-tracker-component-manager](https://github.com/riccomediamonks/scroll-tracker-component-manager) will pickup and execute it’s `enter/leaveView` methods once it’s in/out the viewport. You can also add this attribute(manually) to the _transition-component_ if you would want this same behaviour.

### run sg wizard [type] [name]
``` sh
sg wizard transition-block DummyFoo
```

### Outputs the following folder structure:
    /block
    ├── [ComponentName]/
    │   └── data.yaml
    │   └── preset.js
    │   └── [ComponentName].hbs    
    │   └── [ComponentName].ts
    │   └── [ComponentName].scss
    │   └── [ComponentName]TransitionController.ts        
    └── ...

### data.yaml
The `boolean` scrollComponent will render the `data-scroll-component` attribute to the .hbs file as shown below.

```sh
scrollComponent: true
```

### DummyComponent.hbs
If the element contains the `data-scroll-component`, it will be added to the [scroll-tracker-component-manager](https://github.com/riccomediamonks/scroll-tracker-component-manager) and execute `enterView/leaveView/beyondView` methods

```sh
<link rel="stylesheet" href="./dummy-foo.scss">
<script src="./DummyFoo.ts"></script>

<section
  data-component="dummy-foo"
  class="dummy-foo"
  {{#if scrollComponent}}data-scroll-component{{/if}}
  <h1>dummy-foo</h1>
</section>
```

### DummyFoo.ts
This is where we construct the transitionController.

```sh
import AbstractTransitionBlock from '../AbstractTransitionBlock';
import DummyFooTransitionController from './DummyFooTransitionController';

export default class DummyFoo extends AbstractTransitionBlock {
  public static displayName:string = 'dummy-foo';
  public transitionController:DummyFooTransitionController;

  constructor(el:HTMLElement) {
    super(el);
    this.transitionController = new DummyFooTransitionController(this);
  }
}
```

### DummyFooTransitionController
This is where we create the transitionIn, transitionOut and looping timeline.

```sh
import { MubanTransitionController } from 'muban-transition-component';
import DummyFoo from './DummyFoo';

class DummyFooTransitionController extends MubanTransitionController<DummyFoo>
{
 /**
   * Use this method to setup your transition in timeline
   *
   * @public
   * @param {TimelineLite | TimelineMax} timeline 
   * @param {T} parent The reference to your parent
   * @param {string} id The id of your timeline   
   */
  protected setupTransitionInTimeline(timeline: TimelineLite | TimelineMax, parent:T, id:string): void {
​
  }
​
  /**
   * Use this method to setup your transition out timeline
   *  
   * @public
   * @param {TimelineLite | TimelineMax} timeline 
   * @param {T} parent The reference to your parent
   * @param {string} id The id of your timeline   
   */
  protected setupTransitionOutTimeline(timeline: TimelineLite | TimelineMax, parent:T, id:string): void {
​
  }
​
  /**
   * @public
   * @method setupLoopingAnimationTimeline
   * @param {TimelineMax} timeline 
   * @param {T} parent The reference to your parent
   * @param {string} id The id of your timeline   
   * @description Use this method to setup your looping timeline
   */
  protected setupLoopingAnimationTimeline(timeline: TimelineMax, parent:T, id:string): void {
	  
  }
}

export default DummyFooTransitionController;
```