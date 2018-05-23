The transition controller uses the [seng-event](https://github.com/mediamonks/seng-event) module to dispatch events. The following events are dispatched:

* TransitionInStart
* TransitionInComplete
* TransitionOutStart
* TransitionOutComplete

You can listen to event the by adding an event listener to the transitionController:

```sh
import { TransitionEvent } from 'transition-controller';
import AbstractTransitionBlock from '../AbstractTransitionBlock';
import DummyFooTransitionController from './DummyFooTransitionController';

export default class DummyFoo extends AbstractTransitionBlock {
  public static displayName:string = 'dummy-foo';
  public transitionController:DummyFooTransitionController;

  constructor(el:HTMLElement) {
    super(el);
    this.transitionController = new DummyFooTransitionController(this);

    this.transitionController.addEventListener(TransitionEvent.TRANSITION_IN_START, () => {
        console.log('transition in start');
    });
    this.transitionController.addEventListener(TransitionEvent.TRANSITION_IN_COMPLETE, () => {
       console.log('transition in complete');
    });
    this.transitionController.addEventListener(TransitionEvent.TRANSITION_OUT_START, () => {
      console.log('transition out start');
    });
    this.transitionController.addEventListener(TransitionEvent.TRANSITION_OUT_COMPLETE, () => {
      console.log('transition out complete');
    });   
  }
}
```

_Note: Make sure you remove the listeners when the component get's destroyed_
