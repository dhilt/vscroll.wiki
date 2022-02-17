Datasource is the main part of the integration of the end App and the Virtual scroll engine. Can be seen as the data-fetching mechanism that the end App developer should provide when using vscroll module (directly or via consumer). Through the dependency injection the Datasource gets into the heart of the Virtual scroll engine, and the Scroller requests the Datasource each time it needs the data from the outside to render new data rows. For example, when the user scrolls, it triggers the appropriate processes inside the Virtual scroll engine, which can cause the Scroller to decide that it needs a new pack of data items. The request is achieved by calling the Datasource.get method, which works on the App side and delivers the required piece of data to the Scroller. The Scroller then processes it and updates the UI.

<p align="center">
<img src="https://user-images.githubusercontent.com/4365660/154321436-12790595-7525-4163-8809-b5c7f7577133.gif">
<img src="https://user-images.githubusercontent.com/4365660/154430988-d1654fe4-69b6-4c07-b2ef-3a43560a9b1a.png">
</p>


