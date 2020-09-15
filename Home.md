```java
private void handleGetBasicInfoResponse(GetBasicInfoResponse response, int code) {
        if (code == ApiConst.SERVER_SUCCESS) {
            if (response != null) {
                response.postExecute();
                String userName = response.getUserName();
                String userId = response.getUserId();
                String avatarId = response.getAvataId();
                int gender = response.getGender();
                int age = response.getAge();
                String region = response.getRegionTemp();
                String job = response.getJobTemp();
                mUserInfo = new CallUserInfo(userName, userId, avatarId, gender, age, region, job);
                setUserInfo(mUserInfo);
            }
        } else {
            // finish();
            finishWithAnimation();
        }
    }
```