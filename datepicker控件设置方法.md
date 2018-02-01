Welcome to the SwhyDataAnalytic-1 wiki!
<script src="{% static 'js/ui_datepicker_jquery-ui.js' %}" type="text/javascript"></script>
<link href="{% static 'css/jquery_datepicker.css' %}" rel="stylesheet">
        <script>
            $(function() {
                $( "#datepicker" ).datepicker({
                    showOtherMonths: true,//show days before or after this month
                    selectOtherMonths: true,
                    showButtonPanel: true,
                    autoSize: false,
                    prevText: "<", // Display text for previous month link
		    nextText: ">", // Display text for next month link
                    closeText: "完成", // Display text for close link
                    currentText: "返回", // Display text for current month link
                    monthNames: ["1月","2月","3月","4月","5月","6月", "7月","8月","9月","10月","11月","12月"], // Names of months for drop-down and formatting
                    dayNamesMin: ["日","一","二","三","四","五","六"], // Column headings for days starting at Sunday
                    dateFormat: "yy-mm-dd"
                });
            });
        </script>

调用方法：
<input type="text" id="datepicker">