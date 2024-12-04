![screenshot BJ](https://github.com/M2000Interpreter/Environment/blob/main/bj.png?raw=true)

<pre><code>NoPlayers=4
\\ Dealer get one hidden And one open Card
\\ Player's get two open cards, one at a time
\\ Options for Split and Double Down
\\ If Player has a BlackJack then dealer play for 21, changing cards for other players/splits
\\ Standard Bet 100 credits.  Each player start with 10000 credits
Font "Arial"
Form 50,40
Form   \\ cut border
Cls 7
Print $(4)
Inventory Suits = "♠":=0, "♥":=4, "♦":=4, "♣":=0 'suit -&gt; color
Inventory Cards = "two":=2, "three":=3, "four":=4, "five":=5
Append Cards, "six":=6, "seven":=7, "eight":=8, "nine":=9
Append Cards, "ten":=10, "jack":=10, "queen":=10, "king":=10, "ace":=1
\\ We use Module because each module has own use of dots..
\\ And we call it inside a For Object {} And outside of it
DealerMoney=0
Module PrintCardOnly (k, Suits, Cards) {
          For k {
                Pen Suits(.suit!) {
                        Print Part @(10), Eval$(Suits, .suit)+Eval$(Cards, .card)
                        Print
                   }
        }
}
' Using a stack object
StackPack = Stack
Module AppendArray (N, A) {
      Stack N {Data !A} 
}
Class OneCard {
      suit=-1, Card
Class:
     Module OneCard {
           \\ ? for optional reading
           read ? .suit, .card
     } 
}
\\ 3X52 cards
Dim Pack(Len(Cards)*Len(Suits)*(NoPlayers+1)) \\ Not used here =OneCard()
Pen 1 
Double
Pen 14 {Report 2, "BlackJack"}
Normal
Cls, 2
k=0
\\ fill cards to Pack()
For times=NoPlayers+1 To 1 {
      N=each(Suits)
      While N {
            M=each(Cards)
            While M {
                  Pack(k)=OneCard(N^, M^)
                  k++
            }
      }
}
Rem : DisplayAll() ' in order
Suffle()
Rem : DisplayAll() ' at random positions
Print
' first cut for player
Print "Make a Cut: 0-51:";
Repeat {
      N1=Random(0,51) 
      Try {
            Input ! N1, 10
      }
      Stack StackPack {
            Drop N1
      }
} Until N1&gt;=0 And N1&lt;=51
Print N1
\\ used to pass the Dealer's hidden Card
Hidden=OneCard()
DealerHidden=OneCard()
Class PlayerJB {
      Class PlayerGame {
            \\ Class is a Group Factory - a function whuch return Group
            \\ Class Definition in a Group is local else is Global
            \\ until erased when Definition Holder exit or end (a Module/Function where we define a class)
            Playervalue, Bet
            \\ we can define groups using class like this if class constructor work without parammeters
            OneCard LastCard
            Class:
            \\ Class: means that this module exist only at construction stage
            Module PlayerGame {
                  ' This module as part of constructor
                  ' so has own stack when called as constructor
                 Read .Playervalue, .Bet
                 If Not Empty Then Read .LastCard
            }
      }
      Inventory queue PlayerCards
      OneCard PlayerFaceUp2nd, SplitCard
      Bet=100, PlayerMoney
      Playervalue
      OldPlayerValues=Stack
      Done=false
Class:
      Module PlayerJb (.PlayerMoney) {}
}
Dim Base 1, Players(NoPlayers)=PlayerJB(10000)
Def Val$(x)=If$(x=-1 -&gt; "Black Jack", Str$(x,""))
Card=OneCard()
Function ClearCards {
      Inventory queue ClearCards
      =ClearCards
}
Function PlayerHasNoBlackJack (HasTheDealer) {
      ' we get two parameters
      If Not HasTheDealer Then Exit ' the second parameter droped from stack
      ' now we read 2nd
      Read k
      Def Range(X, X1, X2)=X&gt;=X1 and X&lt;=X2
      m=false
      If k.PlayerCards(0!).card=12 And Range(k.PlayerFaceUp2nd.card,8 ,11) Then m=m or true
      If k.PlayerFaceUp2nd.card=12 And Range(k.PlayerCards(0!).card,8 ,11) Then m=m or true
      =Not m
}
Repeat {
      For i=1 to NoPlayers {
            For Players(i) {
                  .SplitCard=OneCard()
                  .OldPlayerValues=Stack
                  if .done Then Exit
                  If .PlayerMoney&lt;.Bet Then {
                        Print Format$("Player({0}), you run out of money...Bye Bye", i)
                        .done=true
                  } Else {
                        Print format$("Player({0}) Money:",i), .PlayerMoney
                        Print "Play Game ?(Y/N)"
                        If Key$ ~ "[NnΝν]" Then .done=true 
                  }
            }
      }
      AllPlayers=NoPlayers
      BlackJack=false
      PlayersBurst=0
      Clear dealervalue
      DealerCards=ClearCards()
      For i=1 to NoPlayers {
            For Players(i) {
                  If .done Then AllPlayers-- : Exit
                  Clear .playervalue
                   .PlayerCards=ClearCards()
                  Print Format$("Player {0} Hand: 1st Card", i)
                  PlayerCard(&amp;.playervalue, .PlayerCards)
            }
      }
      If AllPlayers=0 Then Print "No More Players" : Exit
      Print "Dealer Hand: 1st Card"
      DealerCard(&amp;dealervalue)
      For i=1 to NoPlayers {
            If Not Players(i).done Then {
                  Print Format$("Player {0} Hand: 2nd Card", i)
                  For Players(i) {
                        NextCard()
                        .PlayerFaceUp2nd&lt;=Card
                        PrintCardOnly Card, Suits, Cards
                  }
            }
      }
      Print "Dealer Hand: 2nd Card"
      NextCard()
      Print @(10), "Face Down Card"
      DealerHidden=Card
      ' now If dealer face up Card is Ace or 10 or Figure can see If has a black jack
      N2=Cards(Card.card!)
      If N2=10 And Cards(DealerCards(0!).card!)=1 Then DealerBlackJack()
      If N2=1 And Cards(DealerCards(0!).card!)=10 Then DealerBlackJack()
      For i=1 to NoPlayers {
           If Not Players(i).done Then {
                  If PlayerHasNoBlackJack(BlackJack, Players(i)) Then For Players(i) {.PlayerMoney-=.Bet : DealerMoney+=.Bet} : Exit
                   For Players(i) {
                         Bet=.Bet
                         Again:
                              Print format$("Player {0} Play", i)
                              if .PlayerCards(0!).card=.PlayerFaceUp2nd.card Then {
                                    If .PlayerMoney&lt;2*.Bet Then exit
                                    Print "Split Cards ?(Y/N)"
                                    If Key$ ~ "[NnΝν]" Then Exit
                                    AllPlayers++
                                    .SplitCard&lt;=.PlayerFaceUp2nd
                                    NextCard()
                                    .PlayerFaceUp2nd&lt;=Card
                                    Stack .OldPlayerValues {Push .PlayerGame(.playervalue, Bet)}
                              }
                              Print "Player Hand:"
                              Hidden=.PlayerFaceUp2nd : .PlayerFaceUp2nd&lt;=OneCard()
                              PrintCardOnly .PlayerCards(0!), Suits, Cards ' show first Card
                              PlayHand(.PlayerCards,&amp;.playervalue, False, False, .PlayerMoney)
                              ' first we get Bet
                              .PlayerMoney-=Bet
                              DealerMoney+=Bet
                              Print
                              If .playervalue&gt;21 Then {
                                    PlayersBurst++
                                    Print "Dealer Win" 
                              } else.if .playervalue=-1 Then {
                                    ' dealer has to play with player now
                                    PlayersBurst++
                                    Print Format$("Dealer play against Player({0})",i)
                                    PrintCardOnly DealerCards(0!), Suits, Cards
                                    Hidden=DealerHidden : DealerHidden=OneCard()
                                    \\ ? means undefined value
                                    PlayHand(DealerCards,&amp;dealervalue, true, true, ?)
                                    If dealervalue&lt;&gt;21 Then {
                                            Print "Player Win", Bet*3/2 : .PlayerMoney+=Bet*5/2 ' one we get before
                                            DealerMoney-=Bet*5/2
                                    } Else {
                                          Print "Dealer Win" 
                                    }
                                    If PlayersBurst&lt;AllPlayers Then {
                                          Clear dealervalue, DealerCards
                                          ' dealer take two cards to play with others
                                          Print "Dealer Hand: 1st Card"
                                          DealerCard(&amp;dealervalue)
                                          Print "Dealer Hand: 2nd Card"
                                          NextCard()
                                          Print @(10), "Face Down Card"
                                          DealerHidden=Card
                                          ' now If dealer face up Card is Ace or 10 or Figure can see If has a black jack
                                          N2=Cards(Card.card!)
                                          If N2=10 And Cards(DealerCards(0!).card!)=1 Then DealerBlackJack()
                                          If N2=1 And Cards(DealerCards(0!).card!)=10 Then DealerBlackJack()
                                    }
                              }
                              ' Data push to end of stack
                              ' Push push to top of stacl
                              ' Read read always from top
                                    If .SplitCard.suit&lt;&gt;-1 Then {
                                    Card=If(Bet&gt;.Bet -&gt; .PlayerCards((Len(.PlayerCards)-1)!), OneCard())
                                    Stack .OldPlayerValues {Data .PlayerGame(.playervalue, Bet, Card) : Read NextGame}
                                    Bet=NextGame.Bet
                                    Drop .PlayerCards Len(.PlayerCards) ' erase all cards
                                    Append .PlayerCards, "Split":=.SplitCard
                                    '.playervalue=Cards(.SplitCard.Card!)  ' this is the same
                                    .playervalue=NextGame.playervalue
                                    NextCard()
                                    .PlayerFaceUp2nd&lt;=Card
                                    .SplitCard.Suit=-1
                                    Goto Again
                              }
                        Card=If(Bet&gt;.Bet -&gt; .PlayerCards((Len(.PlayerCards)-1)!), OneCard())
                        Stack .OldPlayerValues {Data .PlayerGame(.playervalue, Bet, Card)}
                  }
            }
      }
      If PlayersBurst&lt;AllPlayers And Not BlackJack Then {
            Print "Dealer Play"
            PrintCardOnly DealerCards(0!), Suits, Cards
            Hidden=DealerHidden : DealerHidden=OneCard()
            PlayHand(DealerCards,&amp;dealervalue, true, false, ?)
            Pen 5 {
                  Print "Table Results"
                  For i=1 to NoPlayers {
                        For Players(i) {
                              Repeat {
                                    If .done then exit
                                    Stack .OldPlayerValues { Read NextGame }
                                    playervalue=NextGame.playervalue
                                    Bet=NextGame.Bet
                                    If Not playervalue=-1 Then {
                                          If Bet&gt;.Bet then {
                                                Print "Face Up Card"
                                                PrintCardOnly NextGame.LastCard, Suits, Cards
                                          }
                                          If playervalue&gt;21 Then {
                                               Print Format$("Dealer Win Player({0})", i)
                                          } Else.If dealervalue&gt;playervalue And dealervalue&lt;22 Then {
                                               Print Format$("Dealer Win Player({0})", i)
                                          } Else.If dealervalue&gt;21 Or dealervalue&lt;playervalue Then {
                                                Print Format$("Player({0}) Win Dealer", i)
                                                .PlayerMoney+=Bet*2
                                                DealerMoney-=Bet*2
                                          } Else {
                                                Print Format$("Player({0}) keep Bet for next time", i)
                                                 .PlayerMoney+=Bet
                                                DealerMoney-=Bet
                                          }
                                          Print format$("Player({0}): {1}  Dealer: {2}", i, Val$(playervalue), Val$(dealervalue)) 
                                    }
                              } Until Len(.OldPlayerValues)=0
                        }
                  }
            }
      } 
} Always
Print "Dealer Money:", DealerMoney
End
Sub Suffle()
      Print
      Local N=Len(Pack())-1, N2, i, j, total=N*4+4, cur=1
      For j=1 To 4 {
            For i=0 To N {
                  If cur Mod 4=3 Then Print Over format$("Suffle {0:0}%",cur/total*100)
                  N2=random(0, N)
                  While N2=i {N2=random(0, N)}
                  Swap Pack(i), Pack(N2)
                  cur++
            }
      }
      AppendArray StackPack, Pack()
      Print
End Sub
Sub DisplayAll()
      For k=0 To Len(Pack())-1 {
            PrintCard(k)
      }
End Sub
Sub PrintCard(k) 
      For Pack(k) {
            Pen Suits(.suit!) {
                  Print Eval$(Suits, .suit)+Eval$(Cards, .card),
            }
       }
End Sub
Sub NextCard()
            If Len(StackPack)=0 Then {
                  Suffle()
                  Stack StackPack {
                        Drop Random(0, 51)
                  }
            }
            Stack StackPack {
                  Read Card
            }
End Sub
Sub PlayerCard(&amp;acc, MyCards)
      NextCard()
      PrintCardOnly Card, Suits, Cards
      acc+=Cards(Card.Card!)
      Append MyCards, len(MyCards):=Card
End Sub
Sub DealerCard(&amp;acc)
      NextCard()
      PrintCardOnly Card, Suits, Cards
      acc+=Cards(Card.Card!)
      Append DealerCards, len(DealerCards):=Card
End Sub
Sub PlayHand(MyCards, &amp;acc, nomessage, sorryblackjack)
      ' Optional - We have to pass a ? if we have module or Sub
      Read ? MyMoney
      Local N2, morevalues=0, ok, Card=OneCard(), DoublingDown
      If MyCards(0!).card=12 Then morevalues=10
      Repeat {
            If Hidden.suit&gt;=0 Then {
                  N2=Hidden.card
                  PrintCardOnly Hidden, Suits, Cards
                  Append MyCards, Len(MyCards):=Hidden
                  Hidden=OneCard()
            } Else {
                  NextCard()
                  If DoublingDown Then {
                        Print @(10), "Face Down Card"
                  } Else {
                        PrintCardOnly Card, Suits, Cards
                  }
                  N2=Card.Card
                  Append MyCards, Len(MyCards):=Card
            }
            If N2=12 Then {
                  If morevalues=0 Then {
                        morevalues=10
                  } Else N2=13 : morevalues=-50
            }
            If acc=10 And N2=12 And Len(MyCards)=2 Then acc=-1: Pen 15 {Print "BlackJack" }: Exit 
            If morevalues&gt;0 And Cards(if(N2&lt;13 -&gt; N2, 1)!)=10 And Len(MyCards)=2 Then acc=-1: pen 15 {Print "BlackJack" } : Exit
            If N2&lt;=12 Then {
                  acc+=Cards(N2!) 
            } Else acc+=11
            If acc&gt;21 And Not DoublingDown Then Print "Busting" : Exit
            If acc=21 Then Exit 
            If nomessage Then {
                  If sorryblackjack Then {
                              ok=acc&gt;20 Or acc+morevalues=21
                  }  Else  ok=acc&gt;16 Or (acc+morevalues&lt;22 And acc+morevalues&gt;16)
            } Else {
                  If DoublingDown then ok=True : Exit
                  If Len(MyCards)=2 then if acc=9 or acc=10 or acc=11 And acc+morevalues&lt;&gt;21 then DoublingDown=true
                  If DoublingDown then {
                        If MyMoney&gt;=2*Bet Then {
                              Print "Doubling Down ?(Y/N)"
                              DoublingDown=Not Key$ ~ "[NnΝν]"
                        } Else DoublingDown=False
                  }
                  If DoublingDown Then {
                        ' get a card Face Down
                        Bet*=2
                        ok=false 
                  } Else {
                        Print Part "Stand or Hit ?(S/H)"
                        ok=Key$ ~ "[SsΣσ]"
                  }
            } 
      } Until ok
      If acc=-1 Then morevalues=0
      While morevalues&gt;0 {
            If acc+morevalues&lt;22 Then Exit
            morevalues-=10
      }
      If morevalues&lt;0 Then Exit Sub
      acc+=morevalues
End Sub
Sub DealerBlackJack()
      Pen 15 {Print "BlackJack" }
      PrintCardOnly Card, Suits, Cards
      Print "Face Up Card"
      Print "Dealer Win All" 
      BlackJack=True
End Sub
</code></pre>
