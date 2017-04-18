<script type="text/javascript">
	$(function(){
		$('.exchange').click(function(){
		<%if (point < a) {%>
			alert("포인트가 부족합니다.");
		<%} else {%>
			if (confirm("포인트를 교환하시겠습니까?")) {
					alert("포인트를 교환합니다.");
		<%MemberVO pvo = new MemberVO();
					pvo = dao.minusPoint(a, id);
					System.out.println(pvo.getId());
					System.out.println(pvo.getPoint());%>
			} else {
					history(-1);
				}
		<%} ;%>				
		});
	});
	
</script>