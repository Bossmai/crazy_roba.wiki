#####protected void robaDrag(DragDirection direction)
- Provides new drag function which is not affected by screen size.
- DragDirection is a enum type contains {Right, Left, Top, Buttom}. It is the same direction of your finger.

#####protected void robaClickOnView(String view)
- Provides a new function which you can click the target view (button, textview...) by the view name. eg.com.ganji.android:id/qunzu_feature_start_btn

#####protected void robaRandomSleep(int maxSleepSecond)
- Random sleep from 0 to maxSleepSecond - 1;

#####protected void robaRandomTouch()
- Provides a random click which is not affected by the screen size.

#####protected void robaRandomClickOnView()
- Provides a random click on the view.

#####protected int robaGetViewCount(Class viewClass, String resourceId)
- Return the count of the specific views.


#####protected List<View> robaGetViewsWithResourceId(Class viewClass, String resourceName)
- Return an arrayList that contains the specific views.

#####protected void robaWaitForViewByResourceId(String resourceId)
- Wait fot the specific view.

#####protected void robaRandomClickInViews(List<View> targetViews)
- Click a random view in the lists.


