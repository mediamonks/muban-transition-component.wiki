The best part about components is that you can re-use them. This also applies to the timelines that you created for a component. When creating a **transition-component** that contains another **transition-component** you can add the _child-timeline_ to your _main-timeline_. There are 2 different ways of getting a _child-timeline_.

## Method 1:
The first method is by using the components element to find it.

```sh
import { TransitionDirection } from 'transition-controller';

protected setupTransitionInTimeline(timeline: TimelineLite | TimelineMax, parent:T, id:string): void {
   timeline.add(this.getTimeline(parent.element.querySelector('.js-child-component'), TransitionDirection.IN));
}

protected setupTransitionOutTimeline(timeline: TimelineLite | TimelineMax, parent:T, id:string): void {
   timeline.add(this.getTimeline(parent.element.querySelector('.js-child-component'), TransitionDirection.OUT));
}
```

## Method 2:
The second method is by using the instance of the component to find it.

```sh
import getComponentForElement from 'muban-core/lib/utils/getComponentForElement';
import { TransitionDirection } from 'transition-controller';

  protected setupTransitionInTimeline(timeline: TimelineLite | TimelineMax, parent:T, id:string): void {
    const component = getComponentForElement(this.parentController.element.querySelector('.js-child-component'));
    timeline.add(this.getTimeline(component, TransitionDirection.IN));
  }
```