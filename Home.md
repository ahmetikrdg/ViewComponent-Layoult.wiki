Layout sayfası 
@*bu sayfa için home product viewslerde @{Layout=_Layolut;} tanımlamamıza gerek yok çünkü viewde global alanda bunu tanımladık 
layolut tanımlanmayan sayfa bunu kullanır ama mesela _Layolt2 dersen 2. laylutu kullanırsın Layoult=null dersen hiçbirşeyi kullanmaz*@

@* @{
    Layout="_Layoult";//indexcshtml şuan _Layoutl kullandı diyoruz
}buna gerek kalmadı views içinde _viewstart sayfasında layoult tanımladım onu bütün sayfalar kullanır
*@

@{
    Layout="_Layoult2";
} tanımlı olan sayfalarda layouylt2 kullanılır
----------------
componente gelirsek onu bilerek koyduk çünkü index productcontrollerde sürekli catogryi üretiyorduk aynı şeyi 2 kez bunun yerine viewcomponents diye klasör ekledim sonra catogerycomponents adında bir clas içine indexte ürettiğim şeyleri doldurdum sharede gelip components category adında klasör default adında sayfa açtım ve içine category viewlerimi yazdım 
                @await Component.InvokeAsync("Categories")
kullanacağım yerde bu yeter.
