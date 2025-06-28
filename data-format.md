# データ形式
type : object
* ## schedule
  type : object[]  
  予定全般  
  同じdate、同じscopeのobjectが含まれていてはならない
  * ### key
    type : number  
    インデックス
  * ### scope
    type : object  
    この予定に関する情報が影響を及ぼす範囲を指定する
    * #### scopeType
      type : "whole" | "general" | "class" | "user"  
      whole、general、class、userの４種類の値をとる  
      wholeは、学校全体  
      generalは、学年ごとの全体  
      classは、クラスの範囲（時間割変更などは基本的にここ）  
      userは、ユーザーごと（ほとんど使用されない（はず））  
    * #### name
      type : number | string  
      scopeTypeの値がwholeの場合は、指定しない（undefined）  
      scopeTypeの値がgeneralの場合は、numberをとり、学年を表す  
      scopeTypeの値がclassの場合は、stringをとり、クラス名を表す  
      scopeTypeの値がuserの場合は、stringをとり、userIdを用いて誰の予定か示す
  * ### date
    type : string
    「YYYY-MM-DD」の形式  
    （Yは西暦の年、Mは月（1〜12の整数）、Dは日（1〜31の整数））
  * ### scheduleType
    type : string | "[not inherit]"  
    時間割のタイプ（A月 など）  
    [not inherit]は時間割を上位のscopeから継承しない（他の方法で設定した時間割を含む）
  * ### timeType
    type : string  
    時刻のタイプ
  * ### periodScheduleType
    type : object[]  
    その他、１時限目、２時限目、３時限目、・・・
    * #### scheduleType
      type : string  
      時間割のタイプ（A月 など）  
      省略された場合はscheduleTypeを使用
    * #### period
      type : number  
      scheduleTypeのどの時間の教科か  
      1時限目の場合1、2時限目の場合2、・・・  
      省略された場合はperiodScheduleTypeのインデックスを使用
  * ### contents
    type : object[]  
    その他、１時限目、２時限目、３時限目、・・・
    * #### period
      type : number  
      何時限目か、contentsでのインデックスと同じ
    * #### subject
      type : string[]  
      教科名（選択の教科などは、複数入力）  
      [delete]は継承された教科を全て削除（継承された教科には、同じscopeのscheduleTypeやperiodScheduleTypeによる教科も含む）
    * #### time
      type : object
      * ##### startTime
        type : string  
        0:00の形（24時制）で
      * ##### finishTime
        type : string  
        0:00の形（24時制）で
* ## contents
  type : object[]  
  scopeTypeからsubjectまでの全ての値が重複したobjectが存在してはならない
  * ### key
    type : number  
    インデックス
  * ### scope
    type : object  
    この予定に関する情報が影響を及ぼす範囲を指定する
    * #### scopeType
      type : "whole" | "general" | "class" | "user"  
      whole、general、class、userの４種類の値をとる  
      wholeは、学校全体  
      generalは、学年ごとの全体  
      classは、クラスの範囲（時間割変更などは基本的にここ）  
      userは、ユーザーごと（ほとんど使用されない（はず））
    * #### name
      type : number | string  
      scopeTypeの値がwholeの場合は、指定しない（undefined）  
      scopeTypeの値がgeneralの場合は、numberをとり、学年を表す  
      scopeTypeの値がclassの場合は、stringをとり、クラス名を表す  
      scopeTypeの値がuserの場合は、stringをとり、userIdを用いて誰の予定か示す
  * ### contentType
    type : "date" | "times"  
    dateの場合、特定の日付で指定  
    timesの場合、何回後の授業かを指定（「その他」の授業はカウントしない）（scopeTypeがclass、userの場合のみ）
  * ### date
    type : string  
    contentTypeがdateの場合  
    「YYYY-MM-DD」の形式  
    （Yは西暦の年、Mは月（1〜12の整数）、Dは日（1〜31の整数））
  * ### period
    type : number | undefined  
    contentTypeがdateの場合  
    0がその他、1が1時限目、2が2時限目、・・・  
    設定されていないばあい、当日の一番最初の該当する授業
  * ### times
    type : number  
    contentTypeがtimesの場合  
    1が次回、2が2回後、・・・  
    scopeTypeによらずクラスの時間割が基準  
    「その他」の授業はカウントしない
  * ### userId
    type : undefined | string  
    contentTypeがtimesの場合  
    undefinedの場合はクラス（学年）の時間割を参照、stringの場合は個人の時間割を参照
  * ### subject
    type : string  
    該当する教科  
    periodが0の場合は、undefinedでもよい
  * ### submit
    type : string[]  
    提出物  
    提出ありの宿題はsubmitに追加
  * ### homework
    type : string[]  
    宿題
  * ### bring
    type : string[]  
    持ち物
  * ### event
    type : string[]  
    重要なイベント（小テストなど）
  * ### note
    type : string[]  
    備考（その他）
  * ### time
    type : object
    * #### startTime
      type : string  
      0:00の形（24時制）で
    * #### finishTime
      type : string  
      0:00の形（24時制）で
* ## user
  type : object  
  key : userId  
  * ### userId
    type : string  
    ユーザーid（定め方は自由）  
  * ### grade
    type : number  
    学年
  * ### className
    type : string  
    クラス名
  * ### selectClass
    type : object  
    教科の選択  
    時間割を表示する際に、選択していない授業は表示せず、選択した授業は先頭に表示するようにする。
    * #### select
      type : string[]  
      選択した授業
    * #### notSelect
      type : string[]  
      選択していない授業
  * ### lastAccess
    type : string  
    最後にアクセスがあった時間（yyyy-MM-ddTHH:mm:ssの形式)
* ## classes
  type : object  
  key : name
  * ### name
    type : string  
    クラス名
  * ### grade
    type : number  
    学年（１年が1）
  * ### table
    type : object  
    key : scheduleType
    * #### scheduleType
      type : string  
      時間割のタイプ（A月 など）
    * #### schedule
      type : object[]  
      その他（空）、１時限目、２時限目、３時限目、・・・
      * ##### subject
        type : string[]  
        授業名  
        （隔週の授業や、選択教科により変化するものは、複数登録）  
        （要素数が0の可能性もある）
      * ##### userSetting
        type : object  
        key : userId
        * ###### userId
          type : string  
          ユーザーid
        * ###### subject
          type : string[]  
          ユーザーが設定した授業名
* ## school
  type : object
  * ### timeTable
    type : object  
    key : timeType
    * #### timeType
      type : string  
      scheduleのtimeTypeに使用する
    * #### time
      type : object[]  
      その他（空）、１時限目、２時限目、３時限目、・・・
      * ##### startTime
        type : string  
        0:00の形（24時制）で
      * ##### finishTIme
        type : string  
        0:00の形（24時制）で
* ## settings
  type : object
  * ### tableSchedule
    type : object  
    key : startDate
    * #### startDate
      type : string  
      「YYYY-MM-DD」の形式  
      変更が適用される最初の日
    * #### schedules
      type : object  
      key : afterScheduleType
      * ##### beforeScheduleType
        type : string  
        変更するscheduleType
      * ##### afterScheduleType
        type : string  
        beforeScheduleTypeの、変更後の名称
  * ### scheduleTypeOrder
    type : string[]  
    scheduleTypeの表示順。ここに記載がないscheduleTypeは非表示となる。
  * ### timeTypeOrder
    type : string[]  
    timeTypeの表示順。（ここに記載がないtimeTypeは非表示となる。）
  * ### timesStartDate
    type : string  
    「YYYY-MM-DD」の形式  
    contentTypeがtimesの予定の回数カウントの開始日。（データの更新日。）
