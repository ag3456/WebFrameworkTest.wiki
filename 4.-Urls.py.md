```
from django.urls import path, include

from . import views

urlpatterns = [
    
    path('', views.parameterform, name='parameterform'),
    path('dispfiles/', views.dispfiles, name='dispfiles'), #dispfiles is its view
    path('dispfiles/<int:experimentid>/', views.fndwnld, name='fndwnld'), #recieve the experiment id and display the files, fndwnld is its view
	path('dispfiles/<int:experimentid>/<expName>/', views.downloadfiles, name = 'downloadfiles'),
]
```

Every time a request is made, Django will try to match a url with one of these paths. Each path must be linked with the appropriate view from **views.py**. The path with the view is linked together after the first comma in the path function. 

For example, the .../gtfls view is coupled with the views.parameterform. Therefore, whenever a user types in ```http://127.0.0.1:8000/gtfls``` the paramater form view will be displayed. 