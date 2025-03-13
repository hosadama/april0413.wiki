<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>버튼 2개 웹페이지</title>
    <style>
		/* 전체 배경 이미지 설정 */
        body {
            background-image: url('{{ background_image_path }}');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
        }
        /* 버튼 크기 2배로 설정 */
        button {
            font-size: 20px;  /* 텍스트 크기 */
            padding: 33px 70px;  /* 버튼 크기 조정 */
			margin-top: 0px;  /* 버튼 간의 상단 간격 */
            margin-bottom: 5px;
			background-image: url('{{ normal_image_path }}');
			background-size: cover;
			border: none;
			cursor: pointer;
        }
		button:active {
			background-image: url('{{ pressed_image_path }}');
		}
		button:hover {
			opacity:0.7;
		}
    </style>
</head>
<body>
    <h1>음악/동영상 재생</h1>
    
    <!-- 버튼 1: MP3 파일 재생 -->
    <button onclick="playMP3()">버튼 1: MP3 재생</button>
    
    <!-- 버튼 2: MP4 파일 재생 -->
    <button onclick="playMP4()">버튼 2: MP4 재생</button>

    <!-- 오디오 플레이어 -->
    <audio id="audioPlayer" controls>
        <p>이 브라우저는 오디오를 지원하지 않습니다.</p>
    </audio>

    <!-- 비디오 플레이어 -->
    <video id="videoPlayer" controls width="600">
        <p>이 브라우저는 비디오를 지원하지 않습니다.</p>
    </video>

    <script>
        function playMP3() {
            var audioPlayer = document.getElementById("audioPlayer");
            audioPlayer.src = "/play_mp3"; 
            audioPlayer.play();  // 오디오 재생
        }

        function playMP4() {
            var videoPlayer = document.getElementById("videoPlayer");
            videoPlayer.src = "/play_mp4";
            videoPlayer.play();  // 비디오 재생
        }
    </script>
</body>
</html>
