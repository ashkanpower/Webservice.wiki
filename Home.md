        Webservice ws = new Webservice();
        ws.url(Webservice.Urls.config);
        ws.params("data", 10);
        ws.params("page", 1);
        
        ws.perform(new I.Callback2<String, Boolean>("status", "carTypes") {
            @Override
            public void onSuccess(String o, Boolean a) {

            }

            @Override
            public void onError(String error) {

            }
        });