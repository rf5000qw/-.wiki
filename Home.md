嚜築ar status = -1;
var beauty = 0;
var tosend = 0;
var sl;
var eff ="#fUI/UIWindow/Quest/icon6/7#";

function start() {
    action(1, 0, 0);
}

function action(mode, type, selection) {
    if (mode == -1) {
        cm.dispose();
    } else {
        if (mode == 0 && status == 0) {
            cm.dispose();
            return;
        }
        if (mode == 1) {
            status++;
        } else {
            if (status == 0) {
                cm.sendNext("憒���閬���葉隞�店嚗暻潸��活靘����");
                cm.dispose();
            }
            status--;
        }
        if (status == 0) {
            cm.sendSimple("#fUI/UIWindow2.img/Quest/quest_info/summary_icon/summary#\r\n#fUI/UIWindow2.img/QuestAlarm/BtQ/normal/0#閬芣���#r#h ##k�憟踝�������閬��:\r\n#l隢�憟賭�����!!!\r\n\r\n�������:#r " + cm.getPlayer().getCSPoints(1) + " #k暺r\n��������:#r " +cm.getPlayer().getCSPoints(2)  + " #k暺r\n#L3#" + eff + "���蝙�璆���������#L3");
        } else if (status == 1) {
                if(cm.getPlayer().isGM()){
                cm.sendOk("GM can't use ");
                cm.dispose();
				
            } else if (selection == 3) {
                if (cm.getPlayer().getCSPoints(2) <= 0) {
                    cm.sendNext("������銝雲嚗瘜�������");
                    status = -1;
                } else {
                    beauty = 4;
                    cm.sendGetNumber("隢撓�雿輻憭�����������:\r\n#����� 15暺��� : 1暺���r\n", 15, 1, cm.getPlayer().getCSPoints(2));
                }
            }
        }else if (status == 2) {
                if (beauty == 1) {
                if (selection <= 0) {
                    cm.sendOk("頛詨����摮隤�.");
                    cm.dispose();
                }else if(selection>=200){
                    sl=(selection/200)+1;
                } else{
                    sl=3;
                }
            } else if (beauty == 4) {
                if (cm.getPlayer().getCSPoints(2) >= selection) {
                    cm.gainNX(2, - selection);
                    cm.gainNX( + selection / 15);
                    cm.sendOk("������ #r" + selection + " #k璆����#r " + (selection / 15) + " #k璅����");
					cm.dispose();
				} else {
                    cm.sendNext("���撓�����隤歹�瘜�������");
                    cm.dispose();
                }
            }
        }
    }
}