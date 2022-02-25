* mostPopular():
> 메인페이지 용 실시간 인기 급상승 영상을 유튜브 api를 이용하여 리스트 안 딕셔너리 형태로 받아오는 함수

* upload_video_from_dict(dic:dict):
> 딕셔너리를 입력 받아서 upload_main_video, upload_video를 실행시켜준다.

* upload_main_video(title:str, uploadDate:datetime.datetime ,videoId:str,url:str,thumbnail:str,category:str, channel_name:str,Ranking:int,channelId:str,channelurl:str,Img_channel:str):
> db의 mostPopular 부분에 영상 정보를 저장하는 함수

> 영상 정보는 제목, 업로드 날짜, 비디오 고유 ID, 영상 url, 썸네일, 카테고리, 채널 이름, 인기 급상승 순위, 채널 고유 ID, 유튜브 채널 url, 채널 이미지로 구성된다.

> db에는 mostPopular의 인기 급상승 순위에 저장된다. 일정 시간마다 실행하여 업데이트 가능

* upload_video(title:str, uploadDate:datetime.datetime ,videoId:str,url:str,thumbnail:str, category:str, channel_name:str, Ranking:int, channelId:str,channelurl:str,Img_channel:str):
> db의 video 부분에 영상 정보를 저장하는 함수

> db에는 video의 비디오 고유 ID에 저장된다.

* action():
> mostPopular 함수 호출, upload_video_from_dict 호출

* channel(channelID:str):
> 채널 고유 ID를 이용하여 유튜브 api로 채널 이미지를 받아오는 함수
