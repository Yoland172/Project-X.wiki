1. Add ErrorBoundary for cases like this:
<img width="518" alt="image" src="https://github.com/Yoland172/Project-X/assets/39631608/55b9698f-1f6c-4684-8743-48729da87ac0">

Useful links:
https://uk.legacy.reactjs.org/docs/error-boundaries.html
https://www.youtube.com/watch?v=gyqAW0--0Tc

In few words, you can wrap your components with potential errors into ErrorBoundary component and in places like above you can throw error instead of logging it. ErrorBoundary mechanism will handle this errors for you by itself.

Note! Do this changes in separate PR
