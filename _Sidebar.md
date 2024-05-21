**conversation_history_load_impl.dart**  
Firebase에 저장된 대화 내역을 가져오는 스크립트입니다.

**weekely_message_counter_impl**  
주간 메시지 발신량을 가져오는 스크립트입니다.

**env.dart**
API 키를 암호화하여 가져오는 스크립트입니다.

**achieve_bar_chart.dart**
주간 성취도를 그래프를 가져오는 스크립트입니다.

recover_wide_quotation.py
어절 원문의 전각 따옴표들이 분석 결과에서 반각 ascii 문자로 기술된 경우 원문의 문자로 복원하는 스크립트입니다. 만약 따옴표의 개수가 서로 다를 경우 오류를 표시합니다.

remove_sejong_period_error.py
특정한 패턴의 알려진 마침표 오류가 있는 어절 다음에 문장 분리가 나타난 경우 잘못된 문장 분리로 보고 이를 수정하는 스크립트입니다.

detect_sejong_period_error.py
세종 코퍼스에 나타난 마침표 오류가 의심되는 부분을 출력하는 스크립트입니다. 이 스크립트는 자동으로 변환하는 것이 아니라 출력된 결과를 사람이 보고 확인하여 코퍼스를 수정하기위한 것입니다.